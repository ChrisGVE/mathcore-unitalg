# mathcore-unitalg — Specification

**Version:** draft-2 (2026-12-23)
**Status:** draft, pre-freeze
**Target release:** v0.1.0
**Crate kind:** algebra engine (operations on `mathcore_units` types; no catalog data, no Arc<Expr>)

This document specifies the authoritative contract for `mathcore-unitalg`. It
depends on `mathcore-units` (specification version 1, frozen 2026-12-22)
and must be read alongside that document. All section cross-references
of the form `§ N.M of mathcore-units` refer to the mathcore-units
specification at that version.

Two sets of questions are open. The type of symbolic conversion values,
written `Expression` below, is
[issue 2](https://github.com/ChrisGVE/mathcore-unitalg/issues/2). Seven
smaller points are
[issue 5](https://github.com/ChrisGVE/mathcore-unitalg/issues/5); the text
refers to them where they apply.

Once accepted, the public API shapes, error enum variants, and
algorithmic invariants described here are frozen for the v0.x series.
Additions are permitted in minor versions; removals or renames of
public items require a major version bump coordinated with thales and
mathlex.

---

## 1. Scope and non-goals

### 1.1 In scope

- Arithmetic operations on `mathcore_units::UnitExpression`: multiply,
  divide, power (integer), power (rational), additive unification.
- Structural operations: expand (composite → base units), factor (base
  units → most-specific named unit), canonical-form normalization.
- Dimension computation from a `UnitExpression` tree.
- Unit compatibility check (same dimension predicate).
- System selection heuristic (first-wins with fallback, per § 5).
- Symbolic conversion emission: produces an `Expression` fragment
  representing the conversion factor; does not evaluate numerically.
- Transcendental-argument enforcement (sin/cos/exp/log/ln must receive
  a dimensionless or angle-dimensioned unit).
- Token parsing: wraps mathcore-units alias + prefix tables and
  enforces collision-resolution rules from § 6.3 of mathcore-units.
- Error types for all failure modes.
- `no_std + alloc` support.

### 1.2 Out of scope

- Numeric evaluation of conversion factors — this is mathlex-eval's
  and thales's responsibility.
- `Arc<Expr>` interop — mathcore-unitalg has no dependency on thales and never
  touches the Arc<Expr> internal representation.
- Catalog data ownership — the unit catalog, alias tables, and prefix
  tables all live in mathcore-units. mathcore-unitalg queries them, does not
  duplicate them.
- General symbolic algebra over `Expression` trees — any capability
  that goes beyond unit-annotated arithmetic belongs in thales.
- Serde serialization of `UnitExpression` — defined in mathcore-units.
  mathcore-unitalg may serde its own error variants, but introduces no new
  serializable structural types.
- Currency units — rejected per mathcore-units (non-constant conversion
  rates).
- Infotech units — rejected per mathcore-units.

---

## 2. Supporting types

### 2.1 `AdditiveResult`

Returned by `combine_additive`. Carries the unified output unit plus
the conversion factors (as `Expression` fragments) for each operand so
that thales or mathlex can rewrite the main Expression without numeric
evaluation.

```rust
#[derive(Debug, Clone)]
pub struct AdditiveResult {
    /// The unit to use for the combined result.
    pub unified_unit: UnitExpression,
    /// Factor to multiply the first operand's numeric value by before
    /// combining. Expression::Rational(1, 1) when operands already share
    /// the same scale.
    pub factor_for_u1: Expression,
    /// Factor to multiply the second operand's numeric value by before
    /// combining.
    pub factor_for_u2: Expression,
    /// Additive offset to apply to the first operand after scaling.
    /// Expression::Rational(0, 1) for all non-affine conversions.
    pub offset_for_u1: Expression,
    /// Additive offset to apply to the second operand after scaling.
    pub offset_for_u2: Expression,
}
```

**Affine note:** converting a temperature to or from degrees Celsius or
Fahrenheit involves both a scale factor and an additive offset. When an
operand is an affine-conversion unit standing alone (DegreeCelsius,
DegreeFahrenheit; § 4.1), its offset field can be a nonzero symbolic value.
Kelvin and DegreeRankine are linear: both start at absolute zero. The
unified unit is the target unit selected by `choose_system`. Downstream
consumers must apply
`value_new = factor * value_old + offset` for each operand before
combining.

### 2.2 Error enums

#### `DimError`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum DimError {
    /// The two operands have incompatible dimensions for an additive
    /// operation (e.g., adding length to mass).
    IncompatibleDimensions {
        lhs: Dimension,
        rhs: Dimension,
    },
    /// A logarithmic-family unit (dB variant) cannot be combined with
    /// a unit whose logarithmic reference differs, unless one is
    /// dimensionless.
    LogarithmicReferenceMismatch {
        lhs_ref: Option<UnitId>,
        rhs_ref: Option<UnitId>,
    },
    /// System selection failed; no system covers all operands.
    SystemSelectionFailed(SysError),
    /// The root of the scale is not a rational number times a whole power
    /// of π, so `Scale` cannot hold it (e.g., the square root of an acre).
    InexactRoot { num: i32, den: i32 },
}
```

#### `ConvError`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum ConvError {
    /// Source and target units have different dimensions.
    IncompatibleDimensions {
        from: Dimension,
        to: Dimension,
    },
    /// Logarithmic-to-non-logarithmic or mismatched-reference conversion
    /// is not representable as a simple Expression fragment.
    LogarithmicConversionAmbiguous {
        from_ref: Option<UnitId>,
        to_ref: Option<UnitId>,
    },
    /// The FromConstant mechanism produced a missing constant id
    /// (should not occur if catalog and mathcore-constants are in sync,
    /// but reported to surface catalog bugs).
    MissingConstant(ConstantId),
}
```

#### `SysError`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum SysError {
    /// An explicit target system was supplied but at least one unit
    /// cannot be converted to it.
    TargetSystemIncompatible {
        target: System,
        incompatible_unit: UnitExpression,
    },
    /// No system (tried SI, Imperial, None) can cover all supplied units.
    NoCompatibleSystem,
}
```

#### `ArgError`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum ArgError {
    /// Argument to a transcendental function (sin, cos, exp, log, ln)
    /// carries a non-dimensionless, non-angle unit.
    /// The `function` field is under discussion (issue 5, point 5).
    DimensionedArgument {
        function: &'static str,
        found: Dimension,
    },
}
```

#### `ParseError`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum ParseError {
    /// Token did not match any alias or prefix-decomposition.
    UnknownToken(String),
    /// The token is a prefix with no unit after it (e.g., `k`, `kilo`).
    PrefixWithoutAtom { prefix: SiPrefix },
    /// The token is known to be reserved or rejected in unit context
    /// (e.g., bare `c`, bare `e`, `rem`, `gal`).
    ReservedToken(String),
    /// The token is a prefix and a unit, but the unit does not admit the
    /// prefix (e.g., `kkg`, `kft`).
    PrefixNotAllowed {
        prefix: SiPrefix,
        unit: UnitId,
    },
    /// An operator that is syntactically invalid in a unit expression
    /// (e.g., `+`, `-`, `log`, `sin`) was encountered at the given
    /// byte position in the input string.
    InvalidOperator {
        pos: usize,
        found: char,
    },
    /// A `(` was opened but never closed, or a `)` appeared without a
    /// matching `(`. `pos` is the byte offset of the offending
    /// parenthesis.
    UnmatchedParen { pos: usize },
    /// An exponent was found that is neither an integer literal nor a
    /// parenthesised rational `(num/den)`. `pos` is the byte offset of
    /// the `^` operator that introduced the exponent.
    InvalidExponent { pos: usize },
    /// The input string was empty or contained only whitespace.
    EmptyExpression,
}
```

---

## 3. Operations API

Every function listed below is `pub` and lives in the crate root
(`mathcore_unitalg::<fn>`). All `UnitExpression` arguments are borrowed; return
values are owned.

### 3.1 `multiply`

```rust
pub fn multiply(
    u1: &UnitExpression,
    u2: &UnitExpression,
) -> UnitExpression
```

Computes the product of two unit expressions. Semantics:

- Combine dimension exponents additively (per § 2.2 of mathcore-units).
- Multiply scale factors, exactly (§ 4.5).
- Result is returned in canonical form (§ 4.1).

This operation is always valid — two `UnitExpression` values can always
be multiplied, even across systems. The canonical form is written in SI
base units, so the system of the operands is not kept in it; the caller is
responsible for system selection if desired.

**Example:**

```
multiply(Newton, Second)
  → kg·m·s⁻²  ×  s  =  kg·m·s⁻¹   (canonical)
  → (factored) Newton·Second = N·s = kg·m·s⁻¹
```

### 3.2 `divide`

```rust
pub fn divide(
    u1: &UnitExpression,
    u2: &UnitExpression,
) -> UnitExpression
```

Computes the quotient `u1 / u2`. Semantics:

- Combine dimension exponents subtractively (u1 exponent − u2 exponent
  per base).
- Divide scale factors.
- Result is returned in canonical form.

**Example:**

```
divide(Meter, Second)   →   m·s⁻¹
divide(Newton, Meter)   →   kg·s⁻²   (= Pa·m, but canonically kg·s⁻²)
```

### 3.3 `power`

```rust
pub fn power(
    u: &UnitExpression,
    exponent: i32,
) -> UnitExpression
```

Raises a unit expression to an integer power. Semantics:

- Scale each dimension exponent by `exponent`.
- Raise the scale factor to the same power.
- Exponent 0 produces a dimensionless unit (empty Dimension).
- Negative exponents are valid.

**Example:**

```
power(Meter, 2)    →  m²
power(Second, -1)  →  s⁻¹   (= Hertz dimensionally)
power(Newton, 0)   →  (dimensionless, scale 1)
```

### 3.4 `power_rational`

```rust
pub fn power_rational(
    u: &UnitExpression,
    num: i32,
    den: i32,
) -> Result<UnitExpression, DimError>
```

Raises a unit expression to a rational exponent `num/den`. Required for
noise-density contexts such as `V/√Hz` where the exponent is 1/2.

Semantics:

- Each dimension exponent `e` becomes `e * num / den`. This is exact
  only when `e * num` is divisible by `den` for every base in the
  dimension map. When the result would be fractional, return
  `Err(DimError::IncompatibleDimensions)` — fractional dimension
  exponents are not representable in `Dimension` (integer map).
- The scale factor is raised to `num/den`. The result must be a `Scale`
  again: the root of the ratio must be rational and the resulting power of
  π a whole number. Otherwise return `Err(DimError::InexactRoot)`.
- `den` must not be zero; caller contract (panics in debug mode).

**Example:**

```
power_rational(Watt, 1, 2)
  → dimension: L¹·M^(1/2)·T^(-3/2)  — NOT representable → Err
power_rational(m², 1, 2)
  → dimension: L¹ = Meter             → Ok(Meter) with scale 1
power_rational(Hectare, 1, 2)
  → scale 10000 → 100                 → Ok(100 · Meter)
power_rational(Acre, 1, 2)
  → √43560 is irrational              → Err(InexactRoot)
```

### 3.5 `combine_additive`

```rust
pub fn combine_additive(
    u1: &UnitExpression,
    u2: &UnitExpression,
    target: Option<System>,
) -> Result<AdditiveResult, DimError>
```

Unifies two unit expressions for an additive operation (`+` or `−`).
Both operands must be dimension-compatible. Returns the factors and
offsets required to restate both operands in terms of the chosen
unified unit.

The algorithm is:

1. Compute `d1 = dimension(u1)`, `d2 = dimension(u2)`.
2. If `d1 ≠ d2`, return `Err(DimError::IncompatibleDimensions)`.
3. Check logarithmic-reference compatibility (§ 7.3); return
   `Err(DimError::LogarithmicReferenceMismatch)` if they are
   incompatible.
4. Call `choose_system(&[u1.clone(), u2.clone()], target)`. On error,
   return `Err(DimError::SystemSelectionFailed(...))`.
5. Select the target unit from the chosen system's canonical atom for
   the shared dimension.
6. Compute conversion factors and offsets for `u1 → target` and
   `u2 → target` using the `convert` emission algorithm (§ 3.9).
7. Return `AdditiveResult`.

**Example:**

```
combine_additive(Foot, Meter, None)
  d1 = d2 = {Length: 1}  ✓
  choose_system → SI (first-wins; Meter is SI)
  unified_unit = Meter
  factor_for_u1 = 0.3048   (Expression::Literal)
  factor_for_u2 = 1
  offsets = 0
```

### 3.6 `expand`

```rust
pub fn expand(u: &UnitExpression) -> UnitExpression
```

Unfolds composite named units to their base-unit decomposition.
Traverses the `UnitExpression` tree; for each `Atom`, looks up its
`UnitSpec` in the catalog and replaces it with the base-unit product
implied by its `Dimension` map and `Conversion` scale.

Semantics:

- Base units (Meter, Kilogram, Second, Ampere, Kelvin, Mole, Candela,
  Radian) without a prefix are already expanded; they remain as atoms.
- A named derived unit (e.g., `Newton`) whose UnitSpec has dimension
  `{Length:1, Mass:1, Time:-2}` and `Linear` scale 1 expands to
  `Kilogram · Meter · Second⁻²`.
- A prefixed atom (e.g., `kN = Kilo Newton`) expands by folding the
  prefix scale into the literal coefficient: `1000 · Kilogram · Meter ·
Second⁻²`. A prefixed base unit does the same: `km` expands to
  `1000 · Meter`.
- An affine unit (Celsius, Fahrenheit) **standing alone** cannot be
  expanded: its offset has no unit-expression representation. `expand`
  returns the atom unchanged. Callers needing numeric conversion use
  `convert` instead.
- An affine unit **inside a compound** measures a temperature difference,
  so only its scale applies (§ 2.6 of mathcore-units): `W/(m²·°C)` expands
  to `Kilogram · Second⁻³ · Kelvin⁻¹`, and `W/°F` carries the factor 9/5.
- `FromConstant` units (SolarMass, etc.) expand to a `Binary { op: Mul,
left: Literal(1), right: Atom { Kilogram } }` with the constant
  factor represented as `Expression::Variable(constant_symbol)` in the
  caller's expression, not inside `UnitExpression`. The unit type
  remains mass; the scale is symbolic. `expand` returns the dimensional
  atoms without the constant factor (constant factor lives in the
  `Expression` domain, not the `UnitExpression` domain). See issue 5,
  point 1.
- Logarithmic units are not further expanded — their semantic content is
  the logarithmic relationship, not a dimensional product. The atom is
  returned unchanged. `Log` nodes, which are logarithms written out inside
  an expression, are returned unchanged too.
- `expand` always goes down to base units. The one-step form that the
  catalog records in `UnitSpec::composition` (`W = J/s`) is not produced by
  any function here (issue 5, point 7).

The result is a product of `Atom` nodes whose `UnitId` values are all SI
base units, multiplied by `Literal` scale factors where applicable.

### 3.7 `factor`

```rust
pub fn factor(u: &UnitExpression) -> UnitExpression
```

Folds a unit product to the named unit in the catalog that equals it
exactly.

Semantics:

1. If `u` is a single atom, return it unchanged. It is named already, and
   replacing it could change its meaning: a sievert must not become a gray,
   nor `km` become `1000 · m`.
2. Compute `d = dimension(u)` and the total scale `s` of `u` (§ 4.1). If `u`
   has no total scale, return it unchanged.
3. If `d` is dimensionless, return the canonical form. `m/m` is the number
   1, not a steradian or a count.
4. Scan the catalog for all `UnitSpec` entries with dimension `d` and
   `Conversion::Linear { scale }` where `scale` equals `s`.
5. If exactly one matches: return `Atom { id, prefix: None }`.
6. If several match, return the one listed in `PREFERRED` (§ 4.3). Units
   that share dimension and scale differ in meaning, which dimension and
   scale cannot recover, so the most general one is chosen.
7. If none matches: return `u` in canonical form (base-unit product).

Affine, logarithmic and constant-sized units are never the result of
folding a product. They come back only when they are the input (rule 1).

**Example:**

```
factor(expand(Newton))    →   Newton
factor(kg · m · s⁻²)     →   Newton
factor(kg · m² · s⁻²)    →   Joule
factor(kg · m² · s⁻³)    →   Watt      (also VA and var)
factor(kg · s⁻²)          →   kg·s⁻²    (no named match)
factor(Sievert)           →   Sievert
factor(expand(Sievert))   →   Gray      (the meaning is lost in expand)
```

### 3.8 `dimension`

```rust
pub fn dimension(u: &UnitExpression) -> Dimension
```

Computes the `Dimension` (sparse exponent map) of a `UnitExpression`
tree. Pure function; no side effects.

Traversal rules:

| Node                     | Dimension                                              |
| ------------------------ | ------------------------------------------------------ |
| `Atom { id, prefix: _ }` | `catalog::lookup(id).dimension()`                      |
| `Literal(_)`             | empty (dimensionless)                                  |
| `Binary { Mul, l, r }`   | `dim(l) + dim(r)` (add exponents)                      |
| `Binary { Div, l, r }`   | `dim(l) − dim(r)` (subtract exponents)                 |
| `Binary { Pow, l, r }`   | `dim(l) * r` where r must be Literal integer (issue 5) |
| `Binary { Add, l, r }`   | `dim(l)` (additive unification; l and r must be equal) |
| `Binary { Sub, l, r }`   | `dim(l)` (same as Add)                                 |
| `Unary { Neg, child }`   | `dim(child)`                                           |
| `Unary { Inv, child }`   | `−dim(child)` (negate all exponents)                   |
| `Log { _, _ }`           | empty (logarithmic result is dimensionless)            |

**Zero-entry removal:** `Dimension::from_exponents` drops entries with
exponent 0 (§ 2.2 of mathcore-units).

### 3.9 `convert`

```rust
pub fn convert(
    value: Expression,
    from: &UnitExpression,
    to: &UnitExpression,
) -> Result<Expression, ConvError>
```

Emits a symbolic `Expression` fragment that represents `value`
expressed in `to` units. Does not perform numeric evaluation. The
returned `Expression` may contain `Expression::Variable(constant_symbol)`
nodes for `FromConstant` conversions (§ 8).

Pre-condition: `dimension(from) == dimension(to)`. Returns
`Err(ConvError::IncompatibleDimensions)` if not.

Conversion emission by `Conversion` variant of `from` and `to`:

#### Linear → Linear

```
result = value * (scale_from / scale_to)
```

where `scale_from` and `scale_to` are the total scales of `from` and `to`
(§ 4.1), prefixes included. Both are `Scale` values, a rational number
times a power of π, and so is their ratio, which is exact. Emitted as an
`Expression` multiply with a `Rational` literal. When the ratio has a power
of π other than 0, as for degrees to radians (π/180), π is emitted as the
symbolic constant, never as a decimal; how it is written depends on issue 2.

#### Affine → Affine (or Affine → Linear, Linear → Affine)

Each unit's SI canonical value is:

```
x_si = scale * x_unit + offset
```

To convert from → to:

```
x_to = (scale_from * x_from + offset_from - offset_to) / scale_to
```

Emitted as a nested `Expression` multiply + add with `Rational`
literals. When one of the units is Linear, its offset is zero. The formula
needs no power of π, because no temperature unit has one.

The offset applies only when `from` or `to` is the affine atom standing
alone. Inside a compound the affine unit has scale only, and the conversion
is Linear → Linear: `W/(m²·°C)` to `W/(m²·K)` is a factor of 1, without
an offset.

Example: Celsius → Fahrenheit

```
x_F = (1 * x_C + 273.15 - (273.15 - 32*5/9)) / (5/9)
     = x_C * (9/5) + 32
```

#### Logarithmic

The `Conversion::Logarithmic` variant (§ 2.6 of mathcore-units) carries
five fields: `quantity: LogQuantity`, `reference: Option<UnitId>`,
`reference_scale: StaticScale`, `base: LogBase`, and `factor: i32`. The
canonical inversion formula is:

```
x_si = reference_unit_value · reference_scale · base^(x_unit / factor)
```

where `reference_unit_value` is 1 when `reference` is `None` (plain dB or
Neper), and the canonical SI value of the referenced unit otherwise (always
1 in the current catalog: watt and pascal). `base` is 10 for
`LogBase::Ten`, e for `LogBase::E` and 2 for `LogBase::Two`. `x_si` is a
power or a ratio of powers when `quantity` is `Power`, and an amplitude or a
ratio of amplitudes when it is `Amplitude`. § 7.1 lists the values for each
unit.

Logarithmic units cannot be converted to non-logarithmic units via a
simple symbolic factor. `convert` returns
`Err(ConvError::LogarithmicConversionAmbiguous)` when exactly one of `from`
and `to` is a logarithmic unit, or when their `reference` differs. Between
two logarithmic units with the same `reference`, the levels are related by

```
x_to = x_from · (q_from / q_to) · (factor_to / factor_from) · ln(base_from) / ln(base_to)
     + (factor_to / q_to) · log_base_to(R_from^q_from / R_to^q_to)
```

where `R` is the `reference_scale`, and `q` is 1 for `Power` and 2 for
`Amplitude`. `q` accounts for a power going with the square of an
amplitude; leaving it out makes Np to dB wrong by a factor of 2. Different
quantities convert only as plain ratios, with `reference: None`, because the
square of a referenced amplitude is not a power without an impedance. The
catalog gives three cases:

```
same unit (dBm → dBm)     x_to = x_from
x_dBW = x_dBm + 10 · log10(10⁻³ / 1) = x_dBm − 30
x_dB  = x_Np · (2/1) · (10/1) · ln(e)/ln(10) = x_Np · 20/ln(10) ≈ 8.686 · x_Np
```

An offset is emitted as `Expression::Add(value, Rational(-30, 1))`. The
factor 20/ln(10) is irrational and is emitted symbolically; the value type
chosen in issue 2 must be able to represent `ln(10)`.

The dBm → Watt inversion formula (non-symbolic, for reference):

```
P_W = 10⁻³ · 10^(x_dBm / 10)
```

is intentionally NOT emitted by `convert` — the exponential inversion
crosses from the unit-annotation domain into the expression domain and
belongs in thales. `convert` raises `LogarithmicConversionAmbiguous` in
this case; thales handles it at the Expression level.

#### FromConstant

```
result = value * Expression::Variable(constant_symbol(from.id))
         / Expression::Variable(constant_symbol(to.id))
```

where `constant_symbol` maps a `UnitId` to its `ConstantId`'s variable
name (e.g., `UnitId::SolarMass` → `"M_sun"`). When only one side is a
`FromConstant` unit, the other side contributes its `Scale`.
Downstream resolves the variable via `mathcore_constants::lookup(id)`.

### 3.10 `choose_system`

```rust
pub fn choose_system(
    units: &[UnitExpression],
    target: Option<System>,
) -> Result<System, SysError>
```

Selects a unit system for a collection of unit expressions. Full
algorithm in § 5.

### 3.11 `is_compatible`

```rust
pub fn is_compatible(
    u1: &UnitExpression,
    u2: &UnitExpression,
) -> bool
```

Returns `true` iff `dimension(u1) == dimension(u2)`. Dimensionless
(`Count`, `Percent`, empty Dimension) is compatible with all other
dimensionless units and with `Radian` only when the caller explicitly
handles the angle/dimensionless promotion (callers should call
`check_transcendental_argument` for transcendental functions rather than
relying on `is_compatible`).

### 3.12 `check_transcendental_argument`

```rust
pub fn check_transcendental_argument(
    u: &UnitExpression,
) -> Result<(), ArgError>
```

Returns `Ok(())` if `u` is dimensionless (empty Dimension) or has
`Dimension { Angle: 1 }` (pure angle). Returns
`Err(ArgError::DimensionedArgument)` for any other dimension.

Called by thales before applying `sin`, `cos`, `tan`, `exp`, `log`,
`ln` to a node annotated with a unit.

**Examples:**

```
check_transcendental_argument(Radian)       →  Ok(())
check_transcendental_argument(Degree)       →  Ok(())   (dimension = Angle)
check_transcendental_argument(Count)        →  Ok(())   (dimensionless)
check_transcendental_argument(Meter)        →  Err(DimensionedArgument { "sin", {Length:1} })
check_transcendental_argument(Hertz)        →  Err(DimensionedArgument { "sin", {Time:-1} })
```

### 3.13 `parse_token`

```rust
pub fn parse_token(s: &str) -> Result<UnitExpression, ParseError>
```

Parses a single unit token string into a `UnitExpression`. Delegates
to `mathcore_units::lookup_with_prefix`, which already applies the
collision-resolution and prefix rules of § 6 of mathcore-units, and turns a
failed lookup into a specific error. Full algorithm in § 6.

### 3.14 `parse_unit_expression`

```rust
/// Parse a composite unit expression string into a UnitExpression tree.
///
/// Accepts inputs like:
///     "m/s"
///     "kg·m²/s²"       (Unicode middle-dot as multiplication)
///     "kg*m^2/s^2"     (ASCII asterisk + caret)
///     "N·m"
///     "W/(m²·K⁴)"
///     "m^(1/2)"        (rational exponent)
///     "dB"             (bare logarithmic unit)
///
/// Grammar (restricted arithmetic subset per mathcore-units § 2.8 UnitExpression):
///     unit_expr   := term (('*' | '·' | ' ' | '/') term)*
///     term        := atom ('^' exponent)?
///     atom        := TOKEN | '(' unit_expr ')'
///     exponent    := INTEGER | '(' INTEGER '/' INTEGER ')'
///     TOKEN       := symbols resolved via parse_token
///
/// Multiplication operators accepted (all equivalent):
///     '*'  ASCII asterisk
///     '·'  U+00B7 middle dot
///     ' '  whitespace between tokens (implicit multiplication)
///
/// Division is '/'. Parentheses allowed for grouping.
/// Exponentiation '^' takes integer or rational (num/den).
/// Unicode superscripts (²³⁴) accepted as syntactic sugar for ^2, ^3, ^4.
/// ASCII negative exponents (m^-1) are under discussion (issue 5, point 3).
///
/// Operators NOT accepted (rejected with ParseError):
///     '+', '-'    (unit addition is dimension-unification, not syntax)
///     'log', 'ln', 'exp'  (these are operators on UnitExpression tree,
///                           not surface syntax — user can't write
///                           "log(m)" as a unit)
///     'sin', 'cos', ...   (transcendentals never on units)
///
/// Returns a UnitExpression that is:
///     - NOT canonicalized (factor/expand are explicit follow-up calls)
///     - Semantically equivalent to the input string's composition
///
/// Collision resolution for individual tokens follows parse_token rules
/// (mathcore-units § 6.3).
pub fn parse_unit_expression(s: &str) -> Result<UnitExpression, ParseError>;
```

**Implementation note:** `parse_unit_expression` is layered directly on
top of `parse_token`. Each atomic piece of the input (an uninterrupted
run of non-operator, non-parenthesis characters after stripping Unicode
superscripts) is passed to `parse_token`, which enforces alias lookup
and collision resolution. The composite parser is responsible only for
the grammar level: it tokenizes operators and parentheses, resolves
exponent syntax, and assembles the resulting `UnitExpression` tree via
`Binary { Mul | Div | Pow, … }` nodes. This separation ensures that
adding a new unit alias to the catalog or updating a collision-resolution
rule automatically propagates to `parse_unit_expression` with no further
changes.

**Worked examples:**

```
parse_unit_expression("m/s")
  → Binary(Div, Atom(Meter), Atom(Second))

parse_unit_expression("kg·m²/s²")
  → Binary(
      Div,
      Binary(Mul, Atom(Kilogram), Binary(Pow, Atom(Meter), Literal(2))),
      Binary(Pow, Atom(Second), Literal(2))
    )

parse_unit_expression("W/(m²·K⁴)")
  → Binary(
      Div,
      Atom(Watt),
      Binary(Mul,
        Binary(Pow, Atom(Meter), Literal(2)),
        Binary(Pow, Atom(Kelvin), Literal(4))
      )
    )
```

**Error cases:**

```
parse_unit_expression("")          → Err(ParseError::EmptyExpression)
parse_unit_expression("  ")       → Err(ParseError::EmptyExpression)
parse_unit_expression("m+s")      → Err(ParseError::InvalidOperator { pos: 1, found: '+' })
parse_unit_expression("m/s)")     → Err(ParseError::UnmatchedParen { pos: 3 })
parse_unit_expression("m^1.5")    → Err(ParseError::InvalidExponent { pos: 1 })
parse_unit_expression("unkn")     → Err(ParseError::UnknownToken("unkn".to_owned()))
```

---

## 4. Algorithms

### 4.1 Canonical form

A `UnitExpression` in canonical form satisfies:

1. It is a product of `Atom` nodes and at most one `Literal` scale
   coefficient.
2. Atoms are sorted by `BaseDim` (the order defined in
   `BaseDim` discriminant order; see § 2.1 of mathcore-units).
3. Zero-exponent dimensions are absent (matching `Dimension`'s
   zero-omission rule).
4. The overall `UnitExpression` tree structure is:
   - `Literal(scale)` if scale ≠ 1, followed by
   - A chain of `Binary { Mul, Atom { ... }, Binary { Mul, ... } }` for
     positive-exponent bases, then
   - A chain of `Binary { Mul, ..., Binary { Div, 1, Atom { ... } } }` for
     negative-exponent bases. Equivalently, negative exponents use
     `Binary { Pow, Atom, Literal(-n) }`.
5. Two canonical-form `UnitExpression` values for the same unit are
   structurally identical. This is required so that equality (`PartialEq`,
   `Hash`) derived on `UnitExpression` correctly identifies equal units.

**Canonicalization function (internal):**

```rust
fn canonicalize(u: &UnitExpression) -> UnitExpression {
    match total_scale(u) {
        // Dimension::iter yields the exponents in the order of BaseDim.
        Some(scale) => build_canonical(scale, &dimension(u)),
        None => u.clone(),
    }
}
```

`build_canonical` writes the scale, when it is not 1 or when there is no
base unit, followed by one factor per base dimension.

`total_scale(u) -> Option<Scale>` is the size of `u` in the canonical SI
unit of its dimension. It is exact (§ 4.5):

| Node                           | Total scale                                                      |
| ------------------------------ | ---------------------------------------------------------------- |
| `Atom`, `Linear` conversion    | catalog `scale` · 10^(prefix exponent)                           |
| `Atom`, `Affine` conversion    | the same, from the `scale` field; the offset is not part of it   |
| `Atom`, `FromConstant`         | none: the size is not a number known here                        |
| `Atom`, `Logarithmic`          | none: the unit has no size                                       |
| `Literal(s)`                   | `s`                                                              |
| `Binary { Mul, l, r }`         | product                                                          |
| `Binary { Div, l, r }`         | quotient                                                         |
| `Binary { Pow, l, r }`         | power, where r must be Literal integer                           |
| `Binary { Add or Sub, l, r }`  | that of l: the sum is a unification, not an addition of sizes    |
| `Unary { Neg, child }`         | that of the child                                                |
| `Unary { Inv, child }`         | reciprocal                                                       |
| `Log { .. }`                   | none                                                             |

A node with a child that has no total scale has none itself, and neither
has a quotient or reciprocal of zero. An expression without a total scale is
left as it is, so that no factor is lost silently; rule 5 above does not
hold for it yet (issue 5, point 1).

**An affine unit stands alone** when the whole `UnitExpression` is its
`Atom`. Everywhere else it is part of a compound and contributes its scale
only. Canonicalization is meant for compounds; `expand`, `factor` and
`convert` treat the lone affine atom before they compute a scale.

### 4.2 Expansion algorithm

```rust
fn expand(u: &UnitExpression) -> UnitExpression {
    if let UnitExpression::Atom { id, prefix } = u {
        let spec = catalog::lookup(*id);
        match spec.conversion {
            // Standing alone, the offset has no unit-expression form.
            Conversion::Affine { .. } => return u.clone(),
            // The constant factor lives in the Expression domain; the
            // caller incorporates it (issue 5, point 1).
            Conversion::FromConstant { .. } => {
                // 10^(prefix exponent), or 1 without a prefix
                let scale = prefix_scale(*prefix);
                return build_canonical(scale, &spec.dimension());
            }
            _ => {}
        }
    }
    // Linear units, prefixes and affine units inside compounds are all
    // covered by the total scale. Logarithmic atoms and Log nodes have
    // none and are returned unchanged.
    canonicalize(u)
}
```

The base unit of each dimension is a fixed list: Meter, Kilogram, Second,
Ampere, Kelvin, Mole, Candela, Radian. It cannot be derived from the
catalog by looking for one exponent of 1 and a scale of 1, because the lumen
fits that description too.

### 4.3 Factoring algorithm

```rust
/// The unit that stands for each group of units with the same dimension
/// and scale.
const PREFERRED: &[UnitId] = &[
    UnitId::Hertz,   // also Becquerel
    UnitId::Watt,    // also VoltAmpere, Var
    UnitId::Gray,    // also Sievert
    UnitId::Candela, // also Lumen
];

fn factor(u: &UnitExpression) -> UnitExpression {
    if let UnitExpression::Atom { .. } = u {
        return u.clone();
    }
    let Some(s) = total_scale(u) else { return u.clone() };
    let d = dimension(u);
    if d.is_dimensionless() {
        return canonicalize(u);
    }

    // linear_scale is None for every conversion other than Linear.
    let candidates: Vec<UnitId> = catalog::all()
        .iter()
        .filter(|spec| spec.dimension() == d && linear_scale(spec).as_ref() == Some(&s))
        .map(|spec| spec.id)
        .collect();

    match candidates.as_slice() {
        [] => canonicalize(u),
        [only] => atom(*only),
        many => atom(preferred_of(many)),
    }
}
```

The catalog has no priority field, and its order is not part of its
contract (§ 9 of mathcore-units), so the choice is written down here. A
test checks that every group of two or more units with the same dimension
and scale, other than the dimensionless ones, has exactly one member in
`PREFERRED`. A catalog addition that creates a new group fails the test
until the choice is made.

**Round-trip invariant:** for every unit `u` with `Conversion::Linear` and
a dimension, `factor(expand(u))` has the dimension and the scale of `u`. It
is `u` itself unless `u` shares both with a preferred unit. In the current
catalog the exceptions are VoltAmpere and Var (Watt), Sievert (Gray),
Becquerel (Hertz) and Lumen (Candela). Dimensionless units become a plain
number: `factor(expand(Percent))` is `Literal(1/100)`. Affine, logarithmic
and constant-sized units are exempt.

### 4.4 Dimension arithmetic

Dimension operations are applied via the traversal in § 3.8.
The map inside `Dimension` is private, so the helpers build new values
through `Dimension::from_exponents`, which adds up repeated bases and drops
zeros. They are internal to mathcore-unitalg:

```rust
fn dim_add(a: &Dimension, b: &Dimension) -> Dimension {
    Dimension::from_exponents(a.iter().chain(b.iter()))
}

fn dim_sub(a: &Dimension, b: &Dimension) -> Dimension {
    dim_add(a, &dim_scale(b, -1))
}

fn dim_scale(a: &Dimension, factor: i32) -> Dimension {
    Dimension::from_exponents(a.iter().map(|(base, exponent)| {
        let scaled = exponent.checked_mul(factor).expect("the exponent fits in an i32");
        (base, scaled)
    }))
}
```

An exponent outside the `i32` range panics, as in `from_exponents`.

### 4.5 Scale arithmetic

mathcore-units defines two exact number types and no arithmetic on them
(§ 2.6 of mathcore-units). `StaticScale` is the catalog form; it is turned
into `Scale`, a `BigRational` times a whole power of π, before computing.
The helpers are internal:

| Operation             | Ratio            | Power of π    |
| --------------------- | ---------------- | ------------- |
| `scale_mul(a, b)`     | product          | sum           |
| `scale_div(a, b)`     | quotient         | difference    |
| `scale_pow(a, n)`     | power            | `n` times     |
| `scale_root(a, n)`    | exact root       | `1/n` times   |

`scale_root` returns `None` when the ratio has no rational root or the
power of π is not divisible by `n`. Scales are never added: the offsets of
affine units are rational and are combined as `BigRational`.

---

## 5. System selection algorithm

### 5.1 Algorithm

```rust
pub fn choose_system(
    units: &[UnitExpression],
    target: Option<System>,
) -> Result<System, SysError>
```

**Step 1: explicit target.**
If `target = Some(sys)`:

- For every `u` in `units`, verify that a conversion path exists to
  `sys` (i.e., `u`'s atoms are either in `sys` or convertible to
  a unit in `sys` via a Linear or Affine conversion). Dimensionless
  units (`System::None`) are compatible with any target.
- If all compatible: return `Ok(sys)`.
- If any incompatible: return `Err(SysError::TargetSystemIncompatible { target: sys, incompatible_unit: u.clone() })`.

**Step 2: heuristic (no explicit target).**

- Candidate order: `[units[0].system(), System::SI, System::Imperial, System::None]`,
  deduplicated (if `units[0].system()` is SI, the list starts `[SI, Imperial, None]`).
- For each candidate system `sys` in order:
  - Check all `u` in `units` for compatibility with `sys` (same predicate as step 1).
  - If all compatible: return `Ok(sys)`.
- If no candidate covers all units: return `Err(SysError::NoCompatibleSystem)`.

**Compatibility predicate** for unit `u` with system `sys`:

- All `Atom` leaves of `u` have `spec.system == sys` OR `spec.system == System::None`.
- Atoms with `System::None` (dimensionless) are compatible with any system.

### 5.2 Worked examples

**Example A — mixed length units, no target:** (contradicts the example in
§ 3.5; see issue 5, point 2)

```
units = [Foot, Meter]
units[0].system() = Imperial
candidates = [Imperial, SI, None]
Imperial: Foot ✓, Meter ✗ → skip
SI: Foot (convertible to Meter? Foot has system=Imperial) → Foot ✗ → skip
  ↳ wait: compatibility here checks system tag, not conversion existence.
  Meter ✓ SI, Foot ✗ SI → Imperial fails, SI fails
No candidate covers both → Err(NoCompatibleSystem)
```

Caller (mathlex / thales) invokes `combine_additive` which calls
`choose_system`. Receiving `NoCompatibleSystem` triggers an explicit
conversion: the operand in the non-dominant system is converted, then
additive result uses the dominant system's unit.

**Example B — all SI:**

```
units = [Newton, Meter, Second]
units[0].system() = SI
candidates = [SI, Imperial, None]
SI: Newton ✓, Meter ✓, Second ✓ → Ok(SI)
```

**Example C — dimensionless + SI:**

```
units = [Radian, Meter]
Radian.system = SI (per catalog), Meter.system = SI → Ok(SI)
```

**Example D — explicit target incompatible:**

```
units = [Meter], target = Some(Imperial)
Meter.system = SI ≠ Imperial → Err(TargetSystemIncompatible { Imperial, Meter })
```

---

## 6. Tokenizer integration

### 6.1 Overview

mathcore-unitalg exposes two public parsing entry points:

- `parse_token` — converts a **single atomic token** (e.g., `"km"`,
  `"kg"`, `"Hz"`) to a `UnitExpression`. This is the foundation layer.
- `parse_unit_expression` — parses a **composite unit string** (e.g.,
  `"m/s"`, `"kg·m²/s²"`, `"W/(m²·K⁴)"`) by tokenizing operators and
  parentheses, then calling `parse_token` on each atomic piece. This
  is the entry point for mathlex consumers.

Both delegate to `mathcore_units` alias and prefix tables but enforce
collision-resolution rules centrally. `parse_unit_expression` reuses
`parse_token` entirely for atom resolution; it adds no independent
alias logic.

### 6.2 `parse_token` algorithm

```rust
fn parse_token(s: &str) -> Result<UnitExpression, ParseError> {
    // Step 1: reject known-reserved tokens before any lookup
    if RESERVED_TOKENS.contains(&s) {
        return Err(ParseError::ReservedToken(s.to_owned()));
    }

    // Step 2: symbols, names, aliases and admissible prefixes
    if let Some((prefix, id)) = mathcore_units::lookup_with_prefix(s) {
        return Ok(UnitExpression::Atom { id, prefix });
    }

    // Step 3: say why the lookup failed
    Err(explain_failure(s))
}
```

`explain_failure` tries every prefix in `SiPrefix::ALL` against the start
of the token, by symbol (for micro both `μ` and `µ`) and by name:

- Nothing follows the prefix → `PrefixWithoutAtom { prefix }`.
- The symbol or an alias of a unit follows a prefix symbol, or a name of a
  unit follows a prefix name → `PrefixNotAllowed { prefix, unit }`. The
  lookup would have succeeded if the unit admitted the prefix.
- Otherwise → `UnknownToken`. This includes mixed forms such as `kmeter`.

No token has two such explanations in the current catalog, and a test keeps
it so. An ambiguous token cannot occur: § 6.3 of mathcore-units guarantees
at most one reading, and its CI checks it.

`RESERVED_TOKENS` is a static set of strings that a user may well write but
that must not resolve as units:

- `"c"` (speed of light), `"e"` (Euler number or elementary charge): valid
  in the main expression namespace only.
- `"rem"`: obsolete radiation unit, replaced by the sievert.
- `"gal"`, `"qt"`, `"pt"`, `"floz"`, and the names `"gallon"`, `"quart"`,
  `"pint"`, `"fluid_ounce"` with their plurals: UK and US sizes differ, so
  the token must say which one is meant (`gal_uk`, `gal_us`).

### 6.3 Collision resolution (enforced by tokenizer)

The rules below are those of § 6.3 of mathcore-units as seen through
`parse_token`. Each row states the token, the required resolution, and the
mechanism.

| Token | Required resolution     | Mechanism                                                                     |
| ----- | ----------------------- | ----------------------------------------------------------------------------- |
| `T`   | Tesla                   | Direct alias wins; prefix `T` (Tera) requires companion atom                  |
| `TT`  | `(Tera, Tesla)`         | No direct alias; decomp `T` (prefix) + `T` (Tesla)                            |
| `G`   | Gauss (in unit context) | Direct alias wins; prefix `G` (Giga) requires companion atom                  |
| `Gm`  | `(Giga, Meter)`         | No direct alias `Gm`; decomp succeeds                                         |
| `ms`  | `(Milli, Second)`       | Decomp; juxtaposition is never read as a product                              |
| `mas` | `(Milli, ArcSecond)`    | `PREFIXED_ALIASES` in mathcore-units, although ArcSecond admits no prefix     |
| `as`  | `(Atto, Second)`        | Decomp; not an arcsecond                                                      |
| `au`  | AstronomicalUnit        | Direct symbol, over atto + `u`                                                |
| `kg`  | Kilogram                | Direct symbol, over kilo + `g`; same quantity                                 |
| `m`   | Meter                   | Direct alias, bare, case-sensitive                                            |
| `h`   | Hour                    | Direct alias; Hecto requires companion atom                                   |
| `hm`  | `(Hecto, Meter)`        | Decomp                                                                        |
| `d`   | Day                     | Direct alias; Deci requires companion atom                                    |
| `cm`  | `(Centi, Meter)`        | Decomp; Centimeter is not a standalone UnitId                                 |
| `c`   | `ReservedToken` error   | Reserved: speed-of-light constant in main-expr context; not a unit            |
| `e`   | `ReservedToken` error   | Reserved: Euler number / elementary charge                                    |
| `rad` | Radian                  | Direct alias; radiation absorbed-dose `rad` dropped from catalog              |
| `rem` | `ReservedToken` error   | Obsolete; Sievert replaces                                                    |
| `u`   | AtomicMassUnit          | Direct alias; Micro prefix requires `μ` / `µ`                                 |
| `P`   | Poise                   | Direct alias; Peta requires companion atom                                    |
| `R`   | Roentgen                | Direct alias; Ronna requires companion atom                                   |
| `ct`  | Carat                   | Direct alias; Tonne admits no centi                                           |
| `gr`  | Grain                   | Direct alias; never resolves to Gram                                          |
| `g`   | Gram                    | Direct alias, bare                                                            |
| `gal` | `ReservedToken` error   | UK and US sizes differ; likewise `qt`, `pt`, `floz`                           |

### 6.4 Prefix admissibility enforcement

`lookup_with_prefix` applies the prefix policy of each unit (§ 6.4 of
mathcore-units), so a successful lookup is always admissible and
`parse_token` does not check the policy again. A second check against
`UnitSpec::applies_prefix` would be wrong: it would refuse `mas` and `μas`,
which are valid although the policy of ArcSecond is `None`.

`parse_token` only explains refusals, as `PrefixNotAllowed`:

| Token | Refused because                                          |
| ----- | -------------------------------------------------------- |
| `kft` | Foot has policy `None`                                   |
| `kkg` | Kilogram has policy `None`; the prefix target is Gram    |
| `cpc` | Parsec has policy `SiMultiples`: kilo and above only     |

**Printing.** Prefix symbol plus canonical symbol reads back as the same
prefix and unit, with the exceptions of § 6.1 of mathcore-units. A consumer
that prints a `UnitExpression` must write a prefixed ArcSecond as `mas` or
`μas`, and a prefixed AtomicMassUnit with `Da` (`kDa`), because `au` reads
back as the astronomical unit.

### 6.5 `parse_unit_expression` algorithm

```
fn parse_unit_expression(s: &str) -> Result<UnitExpression, ParseError> {
    // Step 1: reject empty / whitespace-only input
    if s.trim().is_empty() {
        return Err(ParseError::EmptyExpression);
    }

    // Step 2: scan for additive operators and transcendental keywords —
    // rejected immediately before any recursive descent. A keyword counts
    // only as a whole token: `kilogram` contains "log", `picosecond` "cos"
    // and `quettanewton` "tan".
    for (pos, ch) in s.char_indices() {
        if ch == '+' || ch == '-' {
            return Err(ParseError::InvalidOperator { pos, found: ch });
        }
    }
    // tokens(s): the runs between operators, parentheses and whitespace
    for (pos, token) in tokens(s) {
        if ["log", "ln", "exp", "sin", "cos", "tan"].contains(&token) {
            let found = token.chars().next().unwrap();
            return Err(ParseError::InvalidOperator { pos, found });
        }
    }

    // Step 3: recursive descent per grammar (§ 3.14)
    //   unit_expr := term (('*' | '·' | ' ' | '/') term)*
    parse_unit_expr_inner(s.trim())
}

// Recursive descent helpers (internal):
//
//   parse_unit_expr_inner(s) → splits on top-level '*', '·', ' ', '/'
//     while respecting parenthesis depth; builds Binary { Mul | Div } nodes.
//
//   parse_term(s) → splits on '^'; calls parse_atom for the base,
//     then parse_exponent for the exponent. Normalises Unicode superscripts
//     (², ³, ⁴, etc.) to their integer values before calling parse_atom.
//
//   parse_atom(s) → if surrounded by matching '(' ')': recurse via
//     parse_unit_expr_inner on the inner slice; otherwise call parse_token(s).
//
//   parse_exponent(s) → if s is a bare INTEGER: return Literal(n);
//     if s matches '(' INTEGER '/' INTEGER ')': return
//       Binary { Div, Literal(num), Literal(den) } (rational exponent);
//     otherwise return Err(ParseError::InvalidExponent { pos }).
//
// Parenthesis balance is checked at each level; an unmatched '(' or ')'
// returns Err(ParseError::UnmatchedParen { pos }).
```

Superscript normalisation table used by `parse_term`:

| Character | Unicode | Normalised integer      |
| --------- | ------- | ----------------------- |
| `²`       | U+00B2  | 2                       |
| `³`       | U+00B3  | 3                       |
| `⁴`       | U+2074  | 4                       |
| `⁵`       | U+2075  | 5                       |
| `⁶`       | U+2076  | 6                       |
| `⁷`       | U+2077  | 7                       |
| `⁸`       | U+2078  | 8                       |
| `⁹`       | U+2079  | 9                       |
| `⁰`       | U+2070  | 0                       |
| `¹`       | U+00B9  | 1                       |
| `⁻`       | U+207B  | negates following digit |

Negative superscripts (`⁻¹`, `⁻²`) are supported: `⁻` followed by a
superscript digit produces the corresponding negative integer exponent.

---

## 7. Logarithmic unit handling

### 7.1 dB family conversions

The dB family uses `Conversion::Logarithmic { quantity, reference,
reference_scale, base, factor }` per § 2.6 of mathcore-units. `LogBase` and
`LogQuantity` are re-exported from there:

```rust
pub use mathcore_units::{LogBase, LogQuantity};
// LogBase::Ten  — base 10 (all dB variants)
// LogBase::E    — base e  (Neper)
// LogBase::Two  — base 2  (reserved, not used in the v0.1.0 catalog)
// LogQuantity::Power, LogQuantity::Amplitude — what the logarithm is taken of
```

The physical SI-inversion formula for each catalog entry
(`x_si = reference_unit_value · reference_scale · base^(x_unit / factor)`):

| UnitId           | `quantity`  | `reference`  | `reference_scale` | `base` | `factor` | SI inversion                              |
| ---------------- | ----------- | ------------ | ----------------- | ------ | -------- | ----------------------------------------- |
| Decibel          | `Power`     | None         | 1                 | Ten    | 10       | power ratio; `10^(x/10)`                  |
| DecibelMilliwatt | `Power`     | Some(Watt)   | 10⁻³              | Ten    | 10       | `P_W = 10⁻³ · 10^(x/10)`                  |
| DecibelWatt      | `Power`     | Some(Watt)   | 1                 | Ten    | 10       | `P_W = 1 · 10^(x/10)`                     |
| DecibelSpl       | `Amplitude` | Some(Pascal) | 2×10⁻⁵            | Ten    | 20       | `p_Pa = 2×10⁻⁵ · 10^(x/20)`               |
| Neper            | `Amplitude` | None         | 1                 | E      | 1        | amplitude ratio; `e^x`                    |

**Power and amplitude:** plain `dB` is always a power ratio, and `Np` always
an amplitude ratio, as in the SI Brochure. `factor` is 10 for a decibel of
power and 20 for a decibel of amplitude, so that the same physical change
has the same number of decibels either way.

**`reference_scale` encodes the per-variant reference level** directly. For
variants with no physical reference (plain Decibel, Neper), `reference` is
`None` and `reference_scale` is 1.

**Neper and decibel:** 1 Np is an amplitude ratio e, hence a power ratio
e², hence `10 · log10(e²) = 20/ln(10) ≈ 8.686 dB`. Equating the two ratios
without squaring would give half of that. `convert(Neper, Decibel)` emits
the exact symbolic factor by the formula of § 3.9.

### 7.2 `combine_additive` and logarithmic units

Mixing dB variants in an additive expression is physically meaningful
only within the same logarithmic reference:

- `dBm + dBm` is not physically additive in the standard sense (power
  adds linearly, not logarithmically). However, for the purpose of
  CAS symbolic manipulation, `combine_additive(dBm, dBm, None)` is
  permitted and returns `unified_unit = dBm`, `factors = (1, 1)`,
  `offsets = (0, 0)`. It is left to the caller to recognize that the
  result is a symbolic expression, not a physical sum.
- `dBm + dBW` have the same dimension (Power) and the same reference (Watt)
  but a different `reference_scale`. `combine_additive` converts `dBW` to `dBm`
  via the 30 dB offset (see § 3.9 logarithmic conversion) and returns
  the result in `dBm`.
- `dBm + Watt` mixes a logarithmic unit with a linear power unit.
  `combine_additive` returns `Err(DimError::LogarithmicReferenceMismatch)`.
  thales must unwrap the logarithmic relationship before combining.
- `Decibel + <dimensionless>` is accepted: plain Decibel is
  dimensionless; a dimensionless addend is compatible. A neper converts by
  the factor of § 3.9; for a plain number see issue 5, point 6.

### 7.3 Logarithmic reference compatibility predicate

```rust
fn log_refs_compatible(
    u1: &UnitExpression,
    u2: &UnitExpression,
) -> Result<(), DimError>
```

An operand is logarithmic when it is an `Atom` whose catalog conversion is
`Conversion::Logarithmic`, and its reference is the `reference` field of
that conversion. `UnitExpression::Log` plays no part in this: it is a
logarithm written out inside an expression, and its own `reference` means
"divided by exactly one of that unit" (§ 2.8 of mathcore-units).

Two unit expressions are logarithmically compatible for additive
operations if:

1. Neither is a logarithmic unit with a reference, OR
2. Both have the same reference: the same unit, or two units that differ in
   `reference_scale` only and convert by an offset (dBm and dBW, § 7.2), OR
3. One is a plain ratio (Decibel, Neper) and the other is also
   dimensionless. See issue 5, point 6, for a plain number.

Any other combination → `Err(DimError::LogarithmicReferenceMismatch)`.

---

## 8. Constant-referenced conversion flow

### 8.1 Pattern

When a `UnitSpec` carries `Conversion::FromConstant { id: ConstantId }`,
the unit's scale factor is not a `StaticScale` — it equals the numeric
value of the physical constant identified by `id`, which is stored in
`mathcore-constants`.

mathcore-unitalg's role in this chain is strictly symbolic:

1. `convert(value, from_unit, to_unit)` where `from_unit` or `to_unit`
   contains a `FromConstant` atom:
   - Emit `Expression::Variable(constant_symbol(id))` in place of the
     numeric scale.
   - The returned `Expression` contains unevaluated `Variable` nodes.
2. mathcore-unitalg never calls `mathcore_constants::lookup`. It does not
   import `mathcore-constants` as a dependency.
3. Downstream consumers (thales, mathlex-eval) either:
   - Leave the variable symbolic (for exact / parametric results), or
   - Substitute by calling `mathcore_constants::lookup(id).value`.

### 8.2 Constant symbol mapping

The mapping from `ConstantId` to the string name used in
`Expression::Variable` is a static table in mathcore-unitalg:

| ConstantId      | Variable string |
| --------------- | --------------- |
| SolarMass       | `"M_sun"`       |
| EarthMass       | `"M_earth"`     |
| JupiterMass     | `"M_J"`         |
| LunarMass       | `"M_moon"`      |
| ElectronMass    | `"m_e"`         |
| ProtonMass      | `"m_p"`         |
| NeutronMass     | `"m_n"`         |
| SolarRadius     | `"R_sun"`       |
| EarthRadius     | `"R_earth"`     |
| SolarLuminosity | `"L_sun"`       |
| AtomicMassUnit  | `"u_amu"`       |

These strings must match the variable names used by mathlex when
parsing expressions containing those symbols. Coordination with the
mathlex catalog is required at integration time.

### 8.3 Symbolic emission example

```
// Convert "1.5 M_sun" to kilograms
convert(
    Expression::Rational(3, 2),      // value = 1.5
    &UnitExpression::Atom { id: UnitId::SolarMass, prefix: None },
    &UnitExpression::Atom { id: UnitId::Kilogram, prefix: None },
)
→ Expression::Mul(
    Expression::Rational(3, 2),
    Expression::Variable("M_sun")    // resolved by downstream
  )
```

---

## 9. Wire format

mathcore-unitalg introduces no new serde types beyond the error enums listed in
§ 2.2. Serialization of `UnitExpression`, `Dimension`, `Scale`, `UnitId`, and
`SiPrefix` is owned entirely by mathcore-units (per § 7 of
mathcore-units).

Error variants are serde-capable when the `serde` feature is enabled,
using the same `#[serde(tag = "kind", content = "value")]` convention
as mathcore-units. This enables structured error reporting over FFI or
RPC transports.

`AdditiveResult` contains `Expression` fields. Serde for `Expression`
is owned by mathlex. When `AdditiveResult` is serialized (e.g., for
wire transport), the enclosing system must enable both mathlex's serde
feature and mathcore-unitalg's serde feature.

---

## 10. Test strategy

### 10.1 Unit tests (per module)

- Every public function has at least one positive test and at least
  one negative test (error path).
- `multiply`, `divide`: commutativity (`multiply(a, b) == multiply(b, a)`);
  associativity with three operands.
- `power`: power 0 returns dimensionless; power 1 is identity;
  negative exponent produces inverse dimension.
- `power_rational`: fractional exponents that result in integer
  dimensions succeed; fractional results fail.
- `dimension`: traversal covers all node variants.
- `total_scale`: every row of the table in § 4.1; exact values with a power
  of π (Degree, Parsec); none for constant-sized and logarithmic units.
- Affine units: `expand(°C)` is unchanged, `expand(W/(m²·°C))` equals
  `expand(W/(m²·K))`, `expand(W/°F)` carries the factor 9/5.
- `is_compatible`: reflexivity, symmetry, incompatible pair.
- `check_transcendental_argument`: all six passing cases (Radian,
  Degree, ArcMinute, ArcSecond, Count, empty); representative failing
  cases (Meter, Kilogram, Hertz).

### 10.2 Catalog coverage test (CI-gated, compile-time or integration)

For every `UnitId` variant:

- `dimension(UnitExpression::Atom { id, prefix: None })` returns a
  non-panicking, valid `Dimension`.
- `expand(Atom { id, None })` completes without panic.
- `factor(expand(Atom { id, None }))` returns a valid `UnitExpression`
  (round-trip test; see § 10.3 for exact equality expectation).

### 10.3 Round-trip tests

For every named unit `id` whose `Conversion` is `Linear` and whose
dimension is not empty, with `u = Atom { id, prefix: None }`:

```
let f = factor(&expand(&u));
assert_eq!(dimension(&f), dimension(&u));
assert_eq!(total_scale(&f), total_scale(&u));
assert_eq!(f, u);   // except the five units listed in § 4.3
```

The test names the five exceptions with their expected result, so that an
unintended sixth one fails. A second test covers the groups themselves: each
has exactly one member in `PREFERRED`. For every unit, with every prefix it
admits, `factor(u) == u`.

Affine units (DegreeCelsius, DegreeFahrenheit), logarithmic units (Decibel
family, Neper) and constant-sized units are excluded from the first
assertions. DegreeRankine is linear and is included.

### 10.4 Collision audit test (CI-gated)

Iterates every token of mathcore-units (symbols, names, aliases,
`PREFIXED_ALIASES` and every admissible prefix-atom decomposition):

1. `parse_token` and `parse_unit_expression` both accept the token and
   return the prefix and unit of `lookup_with_prefix`. This includes
   `kilogram`, which contains a rejected keyword.
2. No token in `RESERVED_TOKENS` resolves in `lookup_with_prefix`.
3. Every inadmissible combination of a prefix and a unit gives exactly one
   `PrefixNotAllowed` explanation, with that prefix and unit. Combinations
   that spell a valid token (`min`) or a reserved one (`pt`) are left out.

This test mirrors the mathcore-units CI audit (§ 6 of mathcore-units)
but tests the enforcement layer in mathcore-unitalg rather than the raw tables.

### 10.5 Dimension arithmetic sanity

```
// Newton / Second = Newton · Hertz dimensionally?
let n = dimension(&Atom(Newton));     // {L:1, M:1, T:-2}
let s = dimension(&Atom(Second));     // {T:1}
let ns_dim = dim_sub(&n, &s);         // {L:1, M:1, T:-3}
let hz = dimension(&Atom(Hertz));     // {T:-1}
let n_hz = dim_add(&n, &hz);          // {L:1, M:1, T:-3}
assert_eq!(ns_dim, n_hz);             // ✓
```

### 10.6 Transcendental-argument check

```
// sin(m) rejected; sin(rad) accepted; sin(1) accepted
assert!(check_transcendental_argument(&Atom(Meter)).is_err());
assert!(check_transcendental_argument(&Atom(Radian)).is_ok());
assert!(check_transcendental_argument(&Literal(one)).is_ok());  // one: Scale
```

### 10.7 Conversion emission

- Linear conversion: `convert(x, Foot, Meter)` emits
  `Mul(x, Rational(3048, 10000))` (exact).
- Affine conversion: `convert(x, DegreeCelsius, DegreeFahrenheit)`
  emits `Add(Mul(x, Rational(9, 5)), Rational(32, 1))`.
- `FromConstant` conversion: `convert(x, SolarMass, Kilogram)` emits
  `Mul(x, Variable("M_sun"))`.
- Conversion with π: `convert(x, Degree, Radian)` emits the exact factor
  π/180, with π symbolic.
- Logarithmic conversion: `convert(x, DecibelMilliwatt, DecibelWatt)` emits
  the offset −30; `convert(x, Neper, Decibel)` emits the factor 20/ln(10),
  not 10/ln(10); `convert(x, DecibelMilliwatt, Watt)` and
  `convert(x, DecibelMilliwatt, DecibelSpl)` fail.
- Affine unit in a compound: `convert(x, W/(m²·°C), W/(m²·K))` emits no
  offset.

### 10.8 `parse_unit_expression` tests

Tests live in `tests/parse_unit_expression.rs`.

**Positive cases — tree shape:**

```rust
// m/s → Div(Meter, Second)
assert_eq!(
    parse_unit_expression("m/s").unwrap(),
    Binary(Div, Atom(Meter), Atom(Second))
);

// kg·m²/s² — Unicode middle-dot and superscripts
assert_eq!(
    parse_unit_expression("kg·m²/s²").unwrap(),
    Binary(Div,
        Binary(Mul, Atom(Kilogram), Binary(Pow, Atom(Meter), Literal(2))),
        Binary(Pow, Atom(Second), Literal(2)))
);

// ASCII asterisk and caret equivalent to Unicode forms
assert_eq!(
    parse_unit_expression("kg*m^2/s^2").unwrap(),
    parse_unit_expression("kg·m²/s²").unwrap()
);

// Parenthesised denominator: W/(m²·K⁴)
assert_eq!(
    parse_unit_expression("W/(m²·K⁴)").unwrap(),
    Binary(Div,
        Atom(Watt),
        Binary(Mul,
            Binary(Pow, Atom(Meter), Literal(2)),
            Binary(Pow, Atom(Kelvin), Literal(4))))
);

// Rational exponent: m^(1/2)
assert_eq!(
    parse_unit_expression("m^(1/2)").unwrap(),
    Binary(Pow, Atom(Meter), Binary(Div, Literal(1), Literal(2)))
);

// Bare single token passes through parse_token unchanged
assert_eq!(
    parse_unit_expression("dB").unwrap(),
    parse_token("dB").unwrap()
);

// Implicit multiplication by whitespace: "kg m" == "kg*m"
assert_eq!(
    parse_unit_expression("kg m").unwrap(),
    parse_unit_expression("kg*m").unwrap()
);
```

**Error cases:**

```rust
assert_eq!(parse_unit_expression("").unwrap_err(),    ParseError::EmptyExpression);
assert_eq!(parse_unit_expression("   ").unwrap_err(), ParseError::EmptyExpression);
assert!(matches!(
    parse_unit_expression("m+s").unwrap_err(),
    ParseError::InvalidOperator { found: '+', .. }
));
assert!(matches!(
    parse_unit_expression("m/s)").unwrap_err(),
    ParseError::UnmatchedParen { .. }
));
assert!(matches!(
    parse_unit_expression("m^1.5").unwrap_err(),
    ParseError::InvalidExponent { .. }
));
// A unit name that contains a keyword is not a function
assert!(parse_unit_expression("kilogram/s").is_ok());
// Unknown token propagated from parse_token
assert!(matches!(
    parse_unit_expression("unkn").unwrap_err(),
    ParseError::UnknownToken(_)
));
```

**Collision resolution propagation:** `parse_unit_expression("TT/s")`
must resolve `TT` as `(Tera, Tesla)` via `parse_token`, consistent
with § 6.3 collision table. Test uses the same expected output as the
`parse_token` collision audit.

---

## 11. Crate layout

```
mathcore-unitalg/
├── Cargo.toml
├── LICENSE
├── NOTICE
├── README.md
├── CLAUDE.md
├── SPECIFICATION.md                 # this file
├── src/
│   ├── lib.rs                       # pub re-exports + crate doc
│   ├── ops.rs                       # multiply, divide, power, power_rational
│   ├── additive.rs                  # combine_additive, AdditiveResult
│   ├── structural.rs                # expand, factor, canonicalize
│   ├── dimension.rs                 # dimension(), dim_add/sub/scale helpers
│   ├── scale.rs                     # total_scale, exact arithmetic on Scale (§ 4.5)
│   ├── convert.rs                   # convert, conversion emission
│   ├── system.rs                    # choose_system, SysError
│   ├── check.rs                     # is_compatible, check_transcendental_argument
│   ├── parse.rs                     # parse_token, parse_unit_expression, RESERVED_TOKENS
│   ├── constants.rs                 # constant_symbol mapping table (§ 8.2)
│   └── error.rs                     # DimError, ConvError, SysError, ArgError, ParseError
└── tests/
    ├── catalog_coverage.rs          # every UnitId round-trips without panic
    ├── collision_audit.rs           # all tokens resolve unambiguously (CI-gated)
    ├── round_trip.rs                # factor(expand(u)) for Linear units (§ 10.3)
    ├── dimension_arithmetic.rs      # sanity checks on dim_add/sub/scale
    ├── convert.rs                   # emission correctness (linear, affine, log, const)
    ├── transcendental.rs            # check_transcendental_argument
    ├── parse_unit_expression.rs     # parse_unit_expression positive + error cases (§ 10.8)
    └── system_selection.rs          # choose_system worked examples
```

---

## 12. Versioning

- v0.1.0 ships the full API surface defined here.
- Minor versions: new public functions, new error variants (additive
  only — removing variants is breaking), extended collision table.
- Breaking changes: any public function signature change, error variant
  removal or rename, algorithmic invariant change (e.g., round-trip
  guarantee relaxed). Requires major bump coordinated with thales and
  mathlex.
- Feature flags:
  - `default = ["std"]`
  - `std`: passed on to mathcore-units; this crate itself needs only `alloc`.
  - `serde`: enables serde derives on error types, and mathcore-units' own
    `serde` feature.

---

## 13. Requirements summary (UA-1..UA-N)

| ID    | Requirement                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Severity |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| UA-1  | `multiply` and `divide` operate on `UnitExpression` by adding/subtracting dimension exponents; result in canonical form                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Blocker  |
| UA-2  | `power` accepts integer exponents including zero and negative                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Blocker  |
| UA-3  | `power_rational` accepts rational exponents; returns error when result dimension exponents are non-integer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Blocker  |
| UA-4  | `combine_additive` enforces dimension equality and logarithmic-reference compatibility before returning `AdditiveResult`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Blocker  |
| UA-5  | `AdditiveResult` carries factor and offset fields as `Expression` values (symbolic, not numeric) for both operands                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-6  | `expand` unfolds all `Linear`-conversion atoms to SI base products; leaves logarithmic atoms and lone affine atoms unchanged; an affine unit inside a compound contributes its scale only                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Blocker  |
| UA-7  | `factor` folds base-unit products to the named catalog entry with the same dimension and scale; a single atom is returned unchanged; where several entries match, the one in `PREFERRED` is chosen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-8  | `factor(expand(u))` has the dimension and scale of `u` for every unit with `Conversion::Linear` and a dimension, and equals `u` except for the units listed in § 4.3; no assertion for affine, logarithmic or constant-sized units                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-9  | `dimension` is a pure, total function over all `UnitExpression` variants                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Blocker  |
| UA-10 | `convert` emits symbolic `Expression` fragments; never evaluates numerically; `FromConstant` units emit `Expression::Variable`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Blocker  |
| UA-11 | Linear and affine conversion formulas are exact (`Scale` arithmetic: big rationals and whole powers of π, no floating-point)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Blocker  |
| UA-12 | `choose_system` implements first-wins heuristic with explicit-target fast path; returns `SysError` when no system covers all operands                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Blocker  |
| UA-13 | `is_compatible` is a pure dimension-equality predicate                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| UA-14 | `check_transcendental_argument` returns `Ok(())` iff dimension is empty or pure angle; all other dimensions return `Err(ArgError)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-15 | `parse_token` delegates to `mathcore_units::lookup_with_prefix`, which resolves collisions (§ 6.3 of mathcore-units); rejects reserved tokens                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Blocker  |
| UA-16 | Prefix admissibility is decided by `lookup_with_prefix`; `parse_token` does not check it again and reports a refused prefix as `PrefixNotAllowed`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Blocker  |
| UA-17 | Canonical form is deterministic: two equal units produce structurally identical `UnitExpression` trees (constant-sized and logarithmic units: issue 5)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Blocker  |
| UA-18 | Collision audit test runs in CI; covers full alias table + prefix decompositions; zero ambiguity tolerance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Blocker  |
| UA-19 | `no_std + alloc` support; no `std`-only dependencies behind the `std` feature flag                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Required |
| UA-20 | No dependency on thales, mathlex, mathlex-eval, or `Arc<Expr>`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Blocker  |
| UA-21 | Logarithmic unit mixing in `combine_additive`: same reference permitted, with an offset where `reference_scale` differs and a factor between neper and decibel; linear + logarithmic rejected                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Required |
| UA-22 | dBm conversion formula documented and tested: `P_W = 0.001 * 10^(x_dBm / 10)` is a thales-level expansion; mathcore-unitalg emits only the offset expression for dB-to-dB conversions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Required |
| UA-23 | Constant symbol mapping table (`ConstantId` → variable string) is static, exhaustive for all `FromConstant` catalog entries, and coordinated with mathlex variable names                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Required |
| UA-24 | `AdditiveResult` serde-capable (opt-in) only when both mathlex serde and mathcore-unitalg serde features are enabled                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Optional |
| UA-25 | Wire format for error enums uses `#[serde(tag = "kind", content = "value")]` consistent with mathcore-units                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Required |
| UA-26 | `parse_unit_expression(s)` parses composite unit strings (`m/s`, `kg·m²/s²`, `W/(m²·K⁴)`) via the grammar in § 3.14, layered on `parse_token`; Unicode middle-dot (`·`) and ASCII asterisk (`*`) are interchangeable multiplication operators; implicit multiplication by whitespace is accepted; Unicode superscript digits (`²³⁴⁵⁶⁷⁸⁹`) are accepted as sugar for integer exponents; additive operators (`+`, `-`) and transcendental keywords (`log`, `ln`, `exp`, `sin`, `cos`, `tan`) are rejected with `ParseError::InvalidOperator`; unmatched parentheses return `ParseError::UnmatchedParen`; non-integer non-rational exponents return `ParseError::InvalidExponent`; empty or whitespace-only input returns `ParseError::EmptyExpression` | Blocker  |

---

## 14. Resolved decisions

Decisions confirmed during spec drafting (2026-04-22):

1. **No `Arc<Expr>` dependency.** mathcore-unitalg operates exclusively on
   `UnitExpression`. thales Rule 1 is upheld because units ride as
   annotations outside the Arc<Expr> computational domain.

2. **Symbolic-only conversion.** `convert` emits `Expression` fragments;
   it never calls mathcore-constants for numeric values. This keeps
   mathcore-unitalg's dependency graph minimal and preserves exact symbolic
   arithmetic for downstream consumers.

3. **Affine units excluded from expand/factor round-trip.** The additive
   offset in Celsius / Fahrenheit has no representation in
   a pure `UnitExpression` dimension product. `expand` returns these
   atoms unchanged when they stand alone; `factor` never produces them from
   a product. Callers needing
   temperature conversion always go through `convert`.

4. **Logarithmic inversion is thales's responsibility.** The dBm → Watt
   inversion (`P_W = 0.001 * 10^(x/10)`) involves an exponential
   applied to the numeric value, not merely a unit scale. This crosses
   the boundary into expression algebra; mathcore-unitalg raises
   `ConvError::LogarithmicConversionAmbiguous` and thales handles the
   rewrite at the `Expression` level.

5. **`power_rational` returns error on fractional dimension exponents.**
   `Dimension` stores integer exponents exclusively (per § 2.2 of
   mathcore-units). Rational exponents that would produce fractional
   entries are rejected with `DimError::IncompatibleDimensions`. The
   primary use case (`V/√Hz`) requires callers to pre-expand units
   before applying the rational power.

6. **First-wins system selection; no heuristic blending.** System
   selection picks the first system that covers all operands. There is
   no weighted voting or partial coverage. If no single system covers
   all operands, the error is raised and the caller must explicitly
   convert at least one operand before retrying. This keeps the
   algorithm deterministic and testable.

7. **Constant symbol strings coordinated with mathlex.** The static
   mapping in § 8.2 must match the variable names mathlex uses for the
   same constants. If mathlex's variable namespace changes, mathcore-unitalg's
   constant symbol table must be updated in the same version wave.
   This coordination is a required integration test (§ 10.4's broader
   scope covers it; a dedicated integration test is noted in
   `tests/collision_audit.rs`).

8. **Error enums are additive-only in minor versions.** Adding a new
   variant to `DimError`, `ConvError`, etc. is permitted in a minor
   version (consumers using `#[non_exhaustive]` patterns are
   unaffected). Removing or renaming a variant is a breaking change.
   All error enums are marked `#[non_exhaustive]` in the implementation.

9. **`combine_additive` accepts same-unit dB addition symbolically.**
   Even though `dBm + dBm` is not physically meaningful as linear
   summation, the CAS operates symbolically and does not inject physics
   interpretations. The caller (thales) decides whether to simplify or
   flag the combination for the user.

10. **No floating-point in mathcore-unitalg core.** All scale factors, offsets,
    and rational exponents are exact: `Scale`, `StaticScale` or `BigRational`
    from mathcore-units, with powers of π kept apart. The
    only path to floating-point is via mathlex-eval or thales's
    numerical evaluation passes. This is consistent with thales Rule 5
    (zero technical debt) and with the alloc-only target.

11. **MI-ISSUE-1 resolved: composite unit parsing via `parse_unit_expression`.**
    The mathlex integration spec identified that `parse_token` only handles
    single-atom tokens (`km`, `kg`, `Hz`) and is therefore insufficient for
    consumers that need to parse composite unit strings such as `m/s`,
    `kg·m²/s²`, and `W/(m²·K⁴)`. The resolution is the new public function
    `parse_unit_expression` (§ 3.14), which adds a grammar layer on top of
    `parse_token`. Individual atoms continue to route through `parse_token`
    so collision-resolution rules and prefix-admissibility enforcement are
    inherited automatically. No changes to `parse_token` are required.
    Requirement UA-26 captures this contract; tests live in
    `tests/parse_unit_expression.rs` (§ 10.8).

Proposed in draft 2 (2026-12-23), to be confirmed in the review:

12. **Units that share dimension and scale fold to one of them.** Watt, VA
    and var; gray and sievert; hertz and becquerel; candela and lumen.
    Dimension and scale cannot tell them apart, so the round trip through
    `expand` is not exact for five units, and `factor` returns the more
    general unit. `factor` leaves a single atom alone, so a sievert that was
    never expanded stays a sievert.

13. **A dimensionless product folds to a number**, never to a steradian,
    count or percent.

14. **An affine unit inside a compound measures a difference.** Only its
    scale applies there; the offset belongs to the lone atom.

15. **`expand` goes to base units only.** A one-step form (`W = J/s`) would
    be a function of its own (issue 5, point 7).

16. **Prefix refusals are explained after the lookup.** mathcore-units
    decides admissibility, and `parse_token` only works out which prefix and
    unit were refused.

---

## 15. Relation to mathcore-units

The three questions raised against earlier drafts of mathcore-units
(logarithm base, dimensionless references, reference level of dBSPL) are
settled in its frozen specification. Two notes remain:

1. **Astronomical units exist twice, on purpose.** `AstronomicalUnit`,
   `LightYear`, and `Parsec` appear in both `UnitId` (§ 2.4) and
   `ConstantId` (§ 4) of mathcore-units. This is intentional per
   mathcore-units § 4: as `UnitId` the entries are
   used in unit-annotation context (`5 ly` = five lightyears of length,
   `Conversion::Linear`); as `ConstantId` they are used in
   main-expression context (`c · t / lightyear` where `lightyear` is a
   named physical constant). The two use cases are disjoint; both are
   legitimate. mathcore-unitalg is unaffected: it handles the `UnitId` side via
   the catalog (`Linear` conversion) and never needs to distinguish
   whether the same quantity also exists as a `ConstantId`.

2. **`y` and `a` are not years.** `yr`, `year` and `years` are. `y` is the
   prefix yocto and `a` the prefix atto, so both alone give
   `PrefixWithoutAtom`.
