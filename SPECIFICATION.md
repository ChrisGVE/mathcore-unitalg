# mathcore-unitalg — Specification

**Version:** draft-3 (2026-12-23)
**Status:** draft, pre-freeze
**Target release:** v0.1.0
**Crate kind:** algebra engine (operations on `mathcore_units` types; no catalog data, no Arc<Expr>)

This document specifies the authoritative contract for `mathcore-unitalg`. It
depends on `mathcore-units` (specification version 1, frozen 2026-12-22)
and must be read alongside that document. All section cross-references
of the form `§ N.M of mathcore-units` refer to the mathcore-units
specification at that version.

Two questions are open. The type of symbolic conversion values, written
`Expression` below, is
[issue 2](https://github.com/ChrisGVE/mathcore-unitalg/issues/2). The
result of a sum across unit systems is point 2 of
[issue 5](https://github.com/ChrisGVE/mathcore-unitalg/issues/5); the text
refers to it where it applies.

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
- Rejection of expressions that are not a unit, such as one with a prefix
  its unit does not admit (§ 3.0).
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

#### `ExpressionError`

The expression handed in is not a unit. Every function that takes a
`UnitExpression` can report it (§ 3.0). The other enums carry it in a
variant `InvalidExpression`.

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum ExpressionError {
    /// The unit does not admit the prefix (e.g., a kilofoot).
    PrefixNotAllowed {
        prefix: SiPrefix,
        unit: UnitId,
    },
    /// An exponent is not a rational number: it has a unit, a constant or a
    /// power of π in it.
    InvalidExponent,
    /// The exponent num/den gives a unit an exponent that is not a whole
    /// number, which `Dimension` cannot hold (e.g., the square root of a
    /// meter).
    FractionalExponent { num: i32, den: i32 },
    /// The root of the scale is not a rational number times a whole power
    /// of π, so `Scale` cannot hold it (e.g., the square root of an acre).
    InexactRoot { num: i32, den: i32 },
    /// A quotient, a reciprocal or a negative power of zero.
    DivisionByZero,
    /// The two sides of an `Add` or `Sub` node have different dimensions.
    IncompatibleTerms {
        lhs: Dimension,
        rhs: Dimension,
    },
    /// An exponent is outside the range of `i32`.
    ExponentOverflow,
    /// The scale needs more than `MAX_SCALE_BITS` (§ 4.6).
    ScaleTooLarge,
    /// The expression nests deeper than `MAX_DEPTH` (§ 4.6).
    TooDeep,
}
```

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
    /// a unit whose logarithmic reference differs, nor with a unit that is
    /// not logarithmic (§ 7.3). A side without a reference is None.
    LogarithmicReferenceMismatch {
        lhs_ref: Option<UnitId>,
        rhs_ref: Option<UnitId>,
    },
    /// System selection failed; no system covers all operands.
    SystemSelectionFailed(SysError),
    /// An operand is not a unit.
    InvalidExpression(ExpressionError),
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
    /// Source or target is not a unit.
    InvalidExpression(ExpressionError),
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
    /// One of the expressions is not a unit.
    InvalidExpression(ExpressionError),
}
```

#### `ArgError`

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum ArgError {
    /// Argument to a transcendental function (sin, cos, exp, log, ln)
    /// carries a non-dimensionless, non-angle unit. The caller knows which
    /// function it was about to apply; this crate is not told.
    DimensionedArgument {
        found: Dimension,
    },
    /// The argument's unit is not a unit.
    InvalidExpression(ExpressionError),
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
    /// (e.g., `+`, `log`, `sin`, or a `-` that is not the sign of an
    /// exponent) was encountered at the given byte position in the input
    /// string.
    InvalidOperator {
        pos: usize,
        found: char,
    },
    /// A `(` was opened but never closed, or a `)` appeared without a
    /// matching `(`. `pos` is the byte offset of the offending
    /// parenthesis.
    UnmatchedParen { pos: usize },
    /// An exponent was found that is neither an integer nor a parenthesised
    /// integer or rational `(num/den)`, that has a zero denominator, or that
    /// does not fit in an `i32`. `pos` is the byte offset of the `^` or of the
    /// first superscript that introduced the exponent.
    InvalidExponent { pos: usize },
    /// The input string was empty or contained only whitespace.
    EmptyExpression,
    /// The expression nests deeper than `MAX_DEPTH` (§ 4.6). `pos` is the
    /// byte offset of the first factor or parenthesis beyond the limit.
    TooDeep { pos: usize },
}
```

---

## 3. Operations API

Every function listed below is `pub` and lives in the crate root
(`mathcore_unitalg::<fn>`). All `UnitExpression` arguments are borrowed; return
values are owned.

**Errors, not panics.** Every mistake a caller can make comes back as an
error that the caller can handle, and never as a made-up or empty result.
The crate panics only for a fault inside itself, such as a broken invariant.
There is no `unwrap`, `expect`, `panic!` or unchecked index on anything that
depends on what the caller supplies. Chris decided this on 2026-12-23 for
every library he writes.

### 3.0 Which expressions are units

A `UnitExpression` can be built, or read from JSON, that means nothing: a
kilofoot, a meter to the power of a second, a meter plus a second.
mathcore-units checks the form only and leaves the rest to this crate (§ 7
of mathcore-units). Every function therefore starts by reducing its
arguments (§ 4.1), and an argument that cannot be reduced gives an
`ExpressionError`. All functions refuse the same expressions, and none of
them returns a made-up unit in place of an error.

- **Prefix.** An atom may have the prefixes that the policy of its unit
  admits (§ 6.4 of mathcore-units), and in addition the pairs in
  `PREFIXED_ALIASES`, which allow the milli- and the microarcsecond. A
  consumer cannot call the policy check of mathcore-units yet
  ([mathcore-units issue 9](https://github.com/ChrisGVE/mathcore-units/issues/9)).
- **Exponent.** The right side of a `Pow` must reduce to a rational number.
  A `Literal` and the quotient that the parser builds for `(1/2)` do.
- **Fractional exponents.** The exponent `num/den` is accepted when every
  unit in the base gets a whole exponent from it: `(m²)^(1/2)` is a meter,
  `m^(1/2)` is a `FractionalExponent`, because `Dimension` holds whole
  numbers only.
- **Zero.** Dividing by an expression with a scale of zero is a
  `DivisionByZero`.
- **Sums.** Both sides of an `Add` or `Sub` must have the same dimension.
- **Limits.** Exponents fit in an `i32`, and the scale and the depth stay
  within the limits of § 4.6.

### 3.1 `multiply`

```rust
pub fn multiply(
    u1: &UnitExpression,
    u2: &UnitExpression,
) -> Result<UnitExpression, ExpressionError>
```

Computes the product of two unit expressions. Semantics:

- Combine dimension exponents additively (per § 2.2 of mathcore-units).
- Multiply scale factors, exactly (§ 4.5).
- Result is returned in canonical form (§ 4.1).

Two units can always be multiplied, even across systems; an error means
that one operand is not a unit. The canonical form is written in SI
base units, so the system of the operands is not kept in it; the caller is
responsible for system selection if desired.

**Example:**

```
multiply(Newton, Second)
  → kg·m·s⁻²  ×  s  =  kg·m·s⁻¹   (canonical)
  → (factored) Newton·Second = N·s = kg·m·s⁻¹

multiply(SolarMass, Meter)
  → M_sun·m   (the solar mass has no numeric scale and stays, § 4.1)
```

### 3.2 `divide`

```rust
pub fn divide(
    u1: &UnitExpression,
    u2: &UnitExpression,
) -> Result<UnitExpression, ExpressionError>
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
) -> Result<UnitExpression, ExpressionError>
```

Raises a unit expression to an integer power. Semantics:

- Scale each dimension exponent by `exponent`.
- Raise the scale factor to the same power.
- Exponent 0 produces a dimensionless unit (empty Dimension).
- Negative exponents are valid, except for a scale of zero.
- Result is returned in canonical form.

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
) -> Result<UnitExpression, ExpressionError>
```

Raises a unit expression to a rational exponent `num/den`. Required for
the square root of a unit, such as the side of a square from its area.

Semantics:

- The exponent `e` of every base unit, and of every unit kept by name
  (§ 4.1), becomes `e * num / den`. When one of the results is not a whole
  number, return `Err(ExpressionError::FractionalExponent)`: `Dimension` is
  an integer map.
- The scale factor is raised to `num/den`. The result must be a `Scale`
  again: the root of the ratio must be rational and the resulting power of
  π a whole number. Otherwise return `Err(ExpressionError::InexactRoot)`.
- `num/den` is brought to lowest terms with a positive denominator first.
  A `den` of zero returns `Err(ExpressionError::DivisionByZero)`.

**Example:**

```
power_rational(Watt, 1, 2)
  → dimension: L¹·M^(1/2)·T^(-3/2)    → Err(FractionalExponent)
power_rational(m², 1, 2)
  → dimension: L¹ = Meter             → Ok(Meter) with scale 1
power_rational(Hectare, 1, 2)
  → scale 10000 → 100                 → Ok(100 · Meter)
power_rational(Acre, 1, 2)
  → √43560 is irrational              → Err(InexactRoot)
```

A noise density such as `V/√Hz` has fractional exponents in SI base units
and cannot be represented, before or after expanding. That follows from the
integer exponents of mathcore-units
([mathcore-units issue 10](https://github.com/ChrisGVE/mathcore-units/issues/10)).
Its square, `V²/Hz`, can.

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

1. Compute `d1 = dimension(u1)`, `d2 = dimension(u2)`. On error, return
   `Err(DimError::InvalidExpression(...))`.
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
pub fn expand(u: &UnitExpression) -> Result<UnitExpression, ExpressionError>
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
- Constant-sized units (`FromConstant`: SolarMass etc.) stay in the result
  by name, alone and in a product. Their size in kilograms or meters is the
  value of a constant, which this crate does not know. `M_sun·N` expands to
  `M_sun · Kilogram · Meter · Second⁻²`. Replacing the solar mass by a
  kilogram would lose a factor of 2·10³⁰ without a trace; `convert` is the
  function that replaces it, and it emits the constant (§ 8).
- Logarithmic units stay by name too: their content is the logarithmic
  relationship, not a dimensional product. An attenuation of `dB/km` expands
  to `1/1000 · dB · Meter⁻¹`.
- A `Log` node, which is a logarithm written out inside an expression, stays
  as well, with its argument in canonical form.
- `expand` always goes down to base units. The one-step form (`W = J/s`) is
  recorded in `UnitSpec::composition` of mathcore-units, where a consumer can
  read it. No function here produces it in v0.1.0; one can be added later
  without breaking anything.

The result is a canonical form (§ 4.1): a `Literal` scale where it is not 1,
the units kept by name, and SI base units. A lone affine atom is the only
exception.

### 3.7 `factor`

```rust
pub fn factor(u: &UnitExpression) -> Result<UnitExpression, ExpressionError>
```

Folds a unit product to the named unit in the catalog that equals it
exactly.

Semantics:

1. If `u` is a single atom, return it unchanged. It is named already, and
   replacing it could change its meaning: a sievert must not become a gray,
   nor `km` become `1000 · m`.
2. Reduce `u` (§ 4.1) to its scale `s`, the units kept by name and the base
   units. If a unit is kept by name, return the canonical form: no single
   catalog unit equals `M_sun·m`.
3. If no base unit is left, return the canonical form. `m/m` is the number
   1, not a steradian or a count.
4. Scan the catalog for all `UnitSpec` entries with the dimension of `u` and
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
pub fn dimension(u: &UnitExpression) -> Result<Dimension, ExpressionError>
```

Computes the `Dimension` (sparse exponent map) of a `UnitExpression`
tree. Pure function; no side effects. It has a result for every
expression that is a unit, and an error for every other one (§ 3.0).

Traversal rules:

| Node                     | Dimension                                              |
| ------------------------ | ------------------------------------------------------ |
| `Atom { id, prefix: _ }` | `catalog::lookup(id).dimension()`                      |
| `Literal(_)`             | empty (dimensionless)                                  |
| `Binary { Mul, l, r }`   | `dim(l) + dim(r)` (add exponents)                      |
| `Binary { Div, l, r }`   | `dim(l) − dim(r)` (subtract exponents)                 |
| `Binary { Pow, l, r }`   | `dim(l) * r`, where r is a rational number (§ 3.0)     |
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

An atom standing alone converts by the formula for its `Conversion`. For
compounds, `from` is divided by `to` and the quotient is reduced (§ 4.1). Its
scale is the factor; base units cancel, because the dimensions are equal; the
constant-sized and logarithmic units that remain contribute as described
under their heading below.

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
and `to` is a logarithmic unit, or when their `reference` differs. A plain
number counts as non-logarithmic: whether the 2 in `3 dB + 2` is a ratio or
a number of decibels cannot be known. Between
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

**Inside a compound** two cases are told apart:

- Decibel and neper without a reference are plain factors, as in an
  attenuation. `dB/m` to `dB/km` is a factor of 1000, and `Np/m` to `dB/m` is
  20/ln(10). In the quotient their exponents must add up to zero; `dB/m` to
  `m⁻¹` is an error, like `dB` to a number.
- A unit with a reference converts only to an equal expression. `dBm/Hz` is a
  level per bandwidth: going to `dBW/Hz` takes 30 off the value and going to
  `dBm/kHz` adds 30, so a factor of 1 or 1000 would be wrong. `convert`
  returns `LogarithmicConversionAmbiguous`.

A `Log` node that does not cancel gives the same error.

#### FromConstant

```
result = value * Expression::Variable(constant_symbol(from.id))
         / Expression::Variable(constant_symbol(to.id))
```

where `constant_symbol` maps a `UnitId` to its `ConstantId`'s variable
name (e.g., `UnitId::SolarMass` → `"M_sun"`). When only one side is a
`FromConstant` unit, the other side contributes its `Scale`. In a compound
each constant appears with the exponent that its unit has in the quotient:
`M_sun·m` to `kg·m` is a factor of `M_sun`.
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
) -> Result<bool, ExpressionError>
```

Returns `Ok(true)` iff `dimension(u1) == dimension(u2)`. Dimensionless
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
check_transcendental_argument(Meter)        →  Err(DimensionedArgument { {Length:1} })
check_transcendental_argument(Hertz)        →  Err(DimensionedArgument { {Time:-1} })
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
///     exponent    := INTEGER | '(' INTEGER ('/' DIGITS)? ')'
///     INTEGER     := '-'? DIGITS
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
/// A '-' is accepted as the sign of an exponent only: "m^-1", "m^(-1/2)".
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
///     - checked for its form only: "m^(1/2)" is returned, and the first
///       function that takes it reports the FractionalExponent (§ 3.0)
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
parse_unit_expression("m-1")      → Err(ParseError::InvalidOperator { pos: 1, found: '-' })
parse_unit_expression("m^1.5")    → Err(ParseError::InvalidExponent { pos: 1 })
parse_unit_expression("m^(1/0)")  → Err(ParseError::InvalidExponent { pos: 1 })
parse_unit_expression("unkn")     → Err(ParseError::UnknownToken("unkn".to_owned()))
```

---

## 4. Algorithms

### 4.1 Canonical form

A `UnitExpression` in canonical form satisfies:

1. It is a product of at most one `Literal` scale, units kept by name, and
   SI base units.
2. **A unit is kept by name** when it has no numeric scale: the
   constant-sized units, whose scale is a constant this crate does not know,
   and the logarithmic units, which have no size. A `Log` node is kept the
   same way, with its argument in canonical form. A prefix goes into the
   scale: `kDa` becomes `1000 · Da`.
3. The order is: scale, units kept by name in the order of their canonical
   symbols, `Log` nodes, base units in the order of `BaseDim` (§ 2.1 of
   mathcore-units). Symbols are compared as strings; unlike the position of a
   `UnitId`, they are part of the contract of mathcore-units. `Log` nodes are
   compared by operator, then reference symbol, then argument.
4. Each unit appears once, with its total exponent. One with exponent 0 is
   absent.
5. The tree is `Binary { Mul, first, Binary { Mul, second, ... } }`. An
   exponent other than 1 is written `Binary { Pow, unit, Literal(n) }`,
   negative ones included. The scale is left out when it is 1, unless nothing
   else is there.
6. Two canonical-form `UnitExpression` values for the same unit are
   structurally identical. This is required so that equality (`PartialEq`,
   `Hash`) derived on `UnitExpression` correctly identifies equal units.

**Reduction (internal).** Every function goes through one traversal, which
is also the only place where an `ExpressionError` arises:

```rust
/// scale · Π named^n · Π base^n
struct Reduced {
    scale: Scale,
    named: BTreeMap<Named, i32>,   // units kept by name and Log nodes
    base: BTreeMap<BaseDim, i32>,  // SI base units
}

fn reduce(u: &UnitExpression) -> Result<Reduced, ExpressionError>

fn canonicalize(u: &UnitExpression) -> Result<UnitExpression, ExpressionError> {
    Ok(build_canonical(&reduce(u)?))
}
```

`dimension` is the sum of `base` and the dimensions of the named units, times
their exponents. The base units in `base` are not the dimension of `u` when a
unit is kept by name: `M_sun·m` has one named unit and the base unit meter,
and its dimension is mass times length.

| Node                          | Reduced form                                                             |
| ----------------------------- | ------------------------------------------------------------------------ |
| `Atom`, `Linear` conversion   | scale: catalog `scale` · 10^(prefix exponent); base: its dimension       |
| `Atom`, `Affine` conversion   | the same, from the `scale` field; the offset is not part of it           |
| `Atom`, `FromConstant`        | scale: 10^(prefix exponent); named: the unit                             |
| `Atom`, `Logarithmic`         | the same                                                                 |
| `Literal(s)`                  | scale `s`                                                                |
| `Binary { Mul, l, r }`        | scales multiplied, exponents added                                       |
| `Binary { Div, l, r }`        | l times r to the power −1                                                |
| `Binary { Pow, l, r }`        | scale to the power, exponents times the power (§ 3.4)                    |
| `Binary { Add or Sub, l, r }` | that of l: the sum is a unification, not an addition of sizes            |
| `Unary { Neg, child }`        | that of the child                                                        |
| `Unary { Inv, child }`        | the child to the power −1                                                |
| `Log { .. }`                  | named: the node, its argument reduced                                    |

The scale is exact (§ 4.5). § 3.0 lists what makes a node fail.

**An affine unit stands alone** when the whole `UnitExpression` is its
`Atom`. Everywhere else it is part of a compound and contributes its scale
only. Canonicalization is meant for compounds; `expand`, `factor` and
`convert` treat the lone affine atom before they compute a scale.

### 4.2 Expansion algorithm

```rust
fn expand(u: &UnitExpression) -> Result<UnitExpression, ExpressionError> {
    let reduced = reduce(u)?;
    // Standing alone, the offset has no unit-expression form.
    if is_lone_affine_atom(u) {
        return Ok(u.clone());
    }
    Ok(build_canonical(&reduced))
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

fn factor(u: &UnitExpression) -> Result<UnitExpression, ExpressionError> {
    let reduced = reduce(u)?;
    if let UnitExpression::Atom { .. } = u {
        return Ok(u.clone());
    }
    if !reduced.named.is_empty() || reduced.base.is_empty() {
        return Ok(build_canonical(&reduced));
    }
    let d = reduced.dimension()?;

    // linear_scale is None for every conversion other than Linear.
    let candidates: Vec<UnitId> = catalog::all()
        .iter()
        .filter(|spec| spec.dimension() == d && linear_scale(spec).as_ref() == Some(&reduced.scale))
        .map(|spec| spec.id)
        .collect();

    Ok(match candidates.as_slice() {
        [] => build_canonical(&reduced),
        [only] => atom(*only),
        many => atom(preferred_of(many)),
    })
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
fn dim_add(a: &Dimension, b: &Dimension) -> Result<Dimension, ExpressionError>
fn dim_scale(a: &Dimension, factor: i32) -> Result<Dimension, ExpressionError>
```

Both add and multiply with `checked_add` and `checked_mul` and return
`ExponentOverflow` when an exponent leaves the `i32` range. They must do so
before calling `from_exponents`, which panics in that case.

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

### 4.6 Limits

A short input can ask for an enormous result: `ft^2000000000` has a scale of
several gigabytes, and a million opening parentheses exhaust the call stack.
Both would end the program instead of returning an error. Two constants, both
public, bound the work:

| Constant         | Value  | What it bounds                                                                  |
| ---------------- | ------ | ------------------------------------------------------------------------------- |
| `MAX_SCALE_BITS` | 65 536 | bits of the numerator and of the denominator of a scale, about 19 700 digits     |
| `MAX_DEPTH`      | 128    | levels of nesting in an expression, and nested parentheses while parsing         |

- The size of a product or power is estimated from its operands before it is
  computed. The estimate is never too small, so nothing large is ever
  allocated. `ft^1000` is far inside the limit.
- A product of units written in a row nests one level per factor, so
  `parse_unit_expression` takes up to 129 factors. JSON is stricter:
  `serde_json` reads about 60 nested operators by default (§ 7 of
  mathcore-units).
- `reduce` visits the children of a node before the node and keeps the
  pending nodes in a `Vec`, not on the call stack. Written as a recursion it
  overflowed a stack of 1 MiB at 128 levels in a debug build; with the `Vec`
  it runs in 64 KiB. The parser recurses only for parentheses, and 128 of them
  fit in 512 KiB.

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
        // `m^-1` and `m^(-1/2)`: the sign of an exponent
        let is_sign = ch == '-' && (s[..pos].ends_with('^') || s[..pos].ends_with("^("));
        if (ch == '+' || ch == '-') && !is_sign {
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
//   parse_exponent(s) → if s is INTEGER or '(' INTEGER ')': return Literal(n);
//     if s matches '(' INTEGER '/' DIGITS ')' and the denominator is not 0:
//       return Binary { Div, Literal(num), Literal(den) } (rational exponent);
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
- `Decibel + <plain number>`, and likewise a count or a percentage, returns
  `Err(DimError::LogarithmicReferenceMismatch)`, with both references `None`.
  The number could be a ratio or a number of decibels, and either reading
  would be wrong half the time. `Decibel + Neper` is accepted; the neper
  converts by the factor of § 3.9.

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

1. Neither contains a logarithmic unit, OR
2. Both are atoms with the same reference: the same unit, or two units that
   differ in `reference_scale` only and convert by an offset (dBm and dBW,
   § 7.2), OR
3. Both are plain ratios: Decibel and Neper in any combination, OR
4. At least one is a compound, and § 3.9 has a factor between the two:
   `dB/m + Np/m`, but not `dBm/Hz + dBW/Hz`.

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
- `power`: power 0 returns dimensionless; power 1 gives the canonical form;
  negative exponent produces inverse dimension.
- `power_rational`: fractional exponents that result in integer
  dimensions succeed; fractional results fail.
- `dimension`: traversal covers all node variants.
- `reduce`: every row of the table in § 4.1; exact values with a power of π
  (Degree, Parsec); constant-sized and logarithmic units kept by name.
- Units kept by name: `multiply(SolarMass, Meter)` contains both, dividing by
  the meter gives the solar mass back, `M_sun/M_sun` is the number 1, and
  `expand(kDa)` is `1000 · Da`.
- Limits, on a thread with a stack of 512 KiB: `ft^2000000000` and
  `((ft^1000)^1000)^1000` give `ScaleTooLarge`; a million parentheses, a
  million factors and a tree a million levels deep give `TooDeep`;
  `power(m², i32::MAX)` gives `ExponentOverflow`; `power_rational(m, 1, 0)`
  gives `DivisionByZero`.
- `ExpressionError`: one test per variant, and each of them through every
  public function that takes a `UnitExpression`.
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

- For every pair of units `a`, `b`: `multiply(a, b) == multiply(b, a)`,
  `divide(multiply(a, b), b) == expand(a)` unless `a` is affine, and
  canonicalizing the product again changes nothing.
- For every prefix, `reduce(Atom { id, Some(prefix) })` succeeds exactly when
  `lookup_with_prefix` reads the prefix name followed by the unit name as that
  pair. The kilo-gram is the one exception, because `kilogram` is a unit.

### 10.3 Round-trip tests

For every named unit `id` whose `Conversion` is `Linear` and whose
dimension is not empty, with `u = Atom { id, prefix: None }`:

```
let f = factor(&expand(&u));
assert_eq!(dimension(&f), dimension(&u));
assert_eq!(reduce(&f)?.scale, reduce(&u)?.scale);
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
let n = dimension(&Atom(Newton))?;    // {L:1, M:1, T:-2}
let s = dimension(&Atom(Second))?;    // {T:1}
let ns_dim = dim_add(&n, &dim_scale(&s, -1)?)?;  // {L:1, M:1, T:-3}
let hz = dimension(&Atom(Hertz))?;    // {T:-1}
let n_hz = dim_add(&n, &hz)?;         // {L:1, M:1, T:-3}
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
- Constant-sized unit in a compound: `convert(x, M_sun·m, kg·m)` emits
  `Mul(x, Variable("M_sun"))`.
- Logarithmic unit in a compound: `dB/m` to `dB/km` emits 1000 and `Np/m` to
  `dB/m` emits 20/ln(10); `dBm/Hz` to `dBW/Hz`, `dBm/Hz` to `dBm/kHz` and
  `dB/m` to `m⁻¹` fail.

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

// ASCII negative exponents, with and without parentheses
for s in ["m^-1", "m^(-1)"] {
    assert_eq!(parse_unit_expression(s).unwrap(), parse_unit_expression("m⁻¹").unwrap());
}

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
for s in ["m^-", "m^", "m⁻", "m^(1/0)", "m^99999999999", "m^s"] {
    assert!(matches!(parse_unit_expression(s).unwrap_err(), ParseError::InvalidExponent { .. }));
}
assert!(matches!(
    parse_unit_expression("m-1").unwrap_err(),
    ParseError::InvalidOperator { found: '-', .. }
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
│   ├── dimension.rs                 # dimension(), dim_add/dim_scale helpers
│   ├── reduce.rs                    # Reduced, reduce, build_canonical (§ 4.1)
│   ├── scale.rs                     # exact arithmetic on Scale (§ 4.5)
│   ├── convert.rs                   # convert, conversion emission
│   ├── system.rs                    # choose_system, SysError
│   ├── check.rs                     # is_compatible, check_transcendental_argument
│   ├── parse.rs                     # parse_token, parse_unit_expression, RESERVED_TOKENS
│   ├── constants.rs                 # constant_symbol mapping table (§ 8.2)
│   └── error.rs                     # ExpressionError, DimError, ConvError, SysError, ArgError, ParseError
└── tests/
    ├── catalog_coverage.rs          # every UnitId round-trips without panic
    ├── collision_audit.rs           # all tokens resolve unambiguously (CI-gated)
    ├── round_trip.rs                # factor(expand(u)) for Linear units (§ 10.3)
    ├── dimension_arithmetic.rs      # sanity checks on dim_add/dim_scale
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
| UA-3  | `power_rational` accepts rational exponents; returns `FractionalExponent` when a resulting exponent is not a whole number and `InexactRoot` when the scale has no exact root | Blocker  |
| UA-4  | `combine_additive` enforces dimension equality and logarithmic-reference compatibility before returning `AdditiveResult`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Blocker  |
| UA-5  | `AdditiveResult` carries factor and offset fields as `Expression` values (symbolic, not numeric) for both operands                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-6  | `expand` unfolds all `Linear`-conversion atoms to SI base products; keeps constant-sized and logarithmic units by name; leaves a lone affine atom unchanged; an affine unit inside a compound contributes its scale only | Blocker  |
| UA-7  | `factor` folds base-unit products to the named catalog entry with the same dimension and scale; a single atom is returned unchanged; where several entries match, the one in `PREFERRED` is chosen                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-8  | `factor(expand(u))` has the dimension and scale of `u` for every unit with `Conversion::Linear` and a dimension, and equals `u` except for the units listed in § 4.3; no assertion for affine, logarithmic or constant-sized units                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-9  | `dimension` is a pure function with a defined result for every `UnitExpression`: a `Dimension`, or an `ExpressionError` when the expression is not a unit | Blocker  |
| UA-10 | `convert` emits symbolic `Expression` fragments; never evaluates numerically; `FromConstant` units emit `Expression::Variable`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Blocker  |
| UA-11 | Linear and affine conversion formulas are exact (`Scale` arithmetic: big rationals and whole powers of π, no floating-point)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Blocker  |
| UA-12 | `choose_system` implements first-wins heuristic with explicit-target fast path; returns `SysError` when no system covers all operands                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Blocker  |
| UA-13 | `is_compatible` is a pure dimension-equality predicate                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Required |
| UA-14 | `check_transcendental_argument` returns `Ok(())` iff dimension is empty or pure angle; all other dimensions return `Err(ArgError)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Blocker  |
| UA-15 | `parse_token` delegates to `mathcore_units::lookup_with_prefix`, which resolves collisions (§ 6.3 of mathcore-units); rejects reserved tokens                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Blocker  |
| UA-16 | Prefix admissibility is decided by `lookup_with_prefix`; `parse_token` does not check it again and reports a refused prefix as `PrefixNotAllowed`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Blocker  |
| UA-17 | Canonical form is deterministic: two equal units produce structurally identical `UnitExpression` trees, constant-sized and logarithmic units included | Blocker  |
| UA-18 | Collision audit test runs in CI; covers full alias table + prefix decompositions; zero ambiguity tolerance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Blocker  |
| UA-19 | `no_std + alloc` support; no `std`-only dependencies behind the `std` feature flag                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Required |
| UA-20 | No dependency on thales, mathlex, mathlex-eval, or `Arc<Expr>`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Blocker  |
| UA-21 | Logarithmic unit mixing in `combine_additive`: same reference permitted, with an offset where `reference_scale` differs and a factor between neper and decibel; linear + logarithmic rejected, a plain number included | Required |
| UA-22 | dBm conversion formula documented and tested: `P_W = 0.001 * 10^(x_dBm / 10)` is a thales-level expansion; mathcore-unitalg emits only the offset expression for dB-to-dB conversions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Required |
| UA-23 | Constant symbol mapping table (`ConstantId` → variable string) is static, exhaustive for all `FromConstant` catalog entries, and coordinated with mathlex variable names                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Required |
| UA-24 | `AdditiveResult` serde-capable (opt-in) only when both mathlex serde and mathcore-unitalg serde features are enabled                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Optional |
| UA-25 | Wire format for error enums uses `#[serde(tag = "kind", content = "value")]` consistent with mathcore-units                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Required |
| UA-26 | `parse_unit_expression(s)` parses composite unit strings (`m/s`, `kg·m²/s²`, `W/(m²·K⁴)`) via the grammar in § 3.14, layered on `parse_token`; Unicode middle-dot (`·`) and ASCII asterisk (`*`) are interchangeable multiplication operators; implicit multiplication by whitespace is accepted; Unicode superscript digits (`²³⁴⁵⁶⁷⁸⁹`) are accepted as sugar for integer exponents; a `-` is accepted as the sign of an exponent (`m^-1`); additive operators (`+`, and `-` elsewhere) and transcendental keywords (`log`, `ln`, `exp`, `sin`, `cos`, `tan`) are rejected with `ParseError::InvalidOperator`; unmatched parentheses return `ParseError::UnmatchedParen`; non-integer non-rational exponents return `ParseError::InvalidExponent`; empty or whitespace-only input returns `ParseError::EmptyExpression` | Blocker  |
| UA-27 | A `UnitExpression` that is not a unit (§ 3.0), such as one with a prefix its unit does not admit, is rejected with an `ExpressionError` by every public function that takes it | Blocker |
| UA-28 | No input from the caller ends the program: every caller mistake is an error, and scale size and nesting depth are limited (§ 4.6) | Blocker |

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
   entries are rejected, since draft 3 with
   `ExpressionError::FractionalExponent`. The use case named here at first,
   `V/√Hz`, cannot be represented at all (§ 3.4).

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
    be a function of its own (decision 23).

16. **Prefix refusals are explained after the lookup.** mathcore-units
    decides admissibility, and `parse_token` only works out which prefix and
    unit were refused.

Proposed in draft 3 (2026-12-23), to be confirmed in the review. They settle
issue 5 except its point 2:

17. **Units without a numeric scale stay in the canonical form by name.** The
    solar mass, the decibel and their like appear next to the base units, so
    a product never loses their size, and equal units have equal trees without
    an exception. `expand(M_sun)` is therefore `M_sun` and no longer a
    kilogram.

18. **A logarithmic unit in a compound is a factor only without a
    reference.** `dB/m` converts to `dB/km` and `Np/m`; `dBm/Hz` converts to
    nothing but itself.

19. **An expression that is not a unit is an error everywhere.** Every
    function that takes a `UnitExpression` returns a `Result`. The
    alternative, a separate check that callers must remember to run, would
    turn a forgotten check into a wrong result.

20. **Negative exponents may be written in ASCII**, `m^-1` and `m^(-1)`. The
    design of mathlex uses `kg*m*s^-2`. A `-` anywhere else stays an error.

21. **`DimensionedArgument` does not name the function.** This crate is not
    told which function is meant, and a `&'static str` cannot be read back
    from JSON. mathlex and thales know the name.

22. **A decibel does not combine with a plain number.** The number could be a
    ratio or a number of decibels. mathcore-units refuses the plain gallon for
    the same reason.

23. **No one-step expansion in v0.1.0.** The catalog has the composition, no
    library has asked for the function, and adding it later breaks nothing.

24. **Two limits keep a short input from exhausting memory or stack:** 65 536
    bits for a scale and 128 levels of nesting (§ 4.6). That caller mistakes
    are errors and never panics is Chris's decision of 2026-12-23; the two
    numbers are proposed.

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
