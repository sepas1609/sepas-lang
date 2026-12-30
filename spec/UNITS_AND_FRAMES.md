# SEPAS Units, Stoichiometry & Reference Frame Specification v1.0

## 1. Fundamental SI Dimensional Vector
Every physical quantity in SEPAS carries a 7-tuple SI dimension vector:
$$\mathbf{d} = (L, M, T, I, \Theta, N, J)$$
representing Length (`m`), Mass (`kg`), Time (`s`), Electric Current (`A`), Thermodynamic Temperature (`K`), Amount of Substance (`mol`), and Luminous Intensity (`cd`).

Dimensionless ratios (`percent`, `ppm`, `ppb`, `ratio`, `fraction`, `radians`, `pH`, `unitless`) have $\mathbf{d} = (0,0,0,0,0,0,0)$ with exact canonical scaling factors (`percent = 1e-2`, `ppm = 1e-6`, `ppb = 1e-9`).

## 2. Natural-Language Unit Grammar
SEPAS accepts natural scientific unit phrases without cryptic abbreviations:
- **Compound denominators**: `grams per liter`, `watts per m2`, `mg per hour`, `meters per second`, `kilograms per cubic meter`, `micromoles per liter per minute`, `joules per kilogram per kelvin`.
- **Powers**: `m2`, `m3`, `s2`, `square meters`, `cubic meters`, `per m2`.
- **Prefix + Base**: Full SI prefixes (`nano`, `micro`, `milli`, `centi`, `kilo`, `mega`, `giga`) combined with base or derived units (`nanomolar`, `millimolar`, `micromolar`, `kilowatts`, `megajoules`, `milligrams`, `millimeters`, `kilopascals`, `millibars`, `millivolts`, `milliamps`).
- **Domain units**: `watts`, `joules`, `pascals`, `bar`, `atm`, `newtons`, `volts`, `amps`, `ohms`, `hertz`, `liters`, `molar`, `mol`, `grams`, `seconds`, `minutes`, `hours`, `days`, `celsius`, `kelvin`, `fahrenheit`, `percent`, `ppm`, `ppb`, `radians`, `degrees`, `daltons`, `mmHg`, `torr`.

## 3. Affine Temperature Semantics
Temperature units distinguish between **absolute temperature** and **temperature differences ($\Delta T$)**:
- Absolute conversion to canonical Kelvin:
  - `celsius`: $T_K = T_C + 273.15$
  - `fahrenheit`: $T_K = (T_F - 32) \times \frac{5}{9} + 273.15$
  - `kelvin`: $T_K = T_K$
- Difference/rate conversion (`celsius per hour`, `kelvin per meter`, or subtraction $T_1 - T_2$):
  - Affine offset is dropped; only scale factor applies ($\Delta 1\,^\circ\text{C} = \Delta 1\,\text{K}$, $\Delta 1\,^\circ\text{F} = \frac{5}{9}\,\text{K}$).
- Adding two absolute affine temperatures ($T_1 + T_2$ in `celsius`) is flagged as a dimensional warning/error unless operating in Kelvin.

## 4. Static Dimensional Rules
1. **Addition / Subtraction (`a + b`, `a - b`)**: $\mathbf{d}(a) = \mathbf{d}(b)$ required; automatic scaling to canonical SI before operation.
2. **Multiplication / Division (`a * b`, `a / b`)**: $\mathbf{d}(a \cdot b) = \mathbf{d}(a) + \mathbf{d}(b)$, $\mathbf{d}(a / b) = \mathbf{d}(a) - \mathbf{d}(b)$.
3. **Exponentiation (`a ^ k`)**: $k$ must be dimensionless; $\mathbf{d}(a^k) = k \cdot \mathbf{d}(a)$.
4. **Transcendental functions (`exp`, `log`, `sin`, `cos`, `tanh`)**: Argument must be dimensionless (or angle in radians for trig).
5. **Identity Pact (`A ≡ B`)**: $\mathbf{d}(A) = \mathbf{d}(B)$ strictly enforced.
6. **Comparisons (`WALL`, `PASS`, `STASIS`)**: Left and right sides must have identical dimensions; unit scaling is automatic (e.g., comparing `0.5 kilowatts` against `600 watts`).

## 5. Coordinate Frame Algebra
Every `Sep` may belong to a named reference frame (`in frame Body`, `in frame ECI`, `in frame LunarSurface`, or inherited from the `REALM`'s default `FRAME`).
- Scalar frame-invariant quantities (`frame = None` or `Scalar`) combine freely with any frame.
- Two Seps in distinct non-scalar frames (`FrameA != FrameB`) **cannot** be added, subtracted, or equated in a `PACT` unless connected through a `PACT` annotated with `transforms FrameA to FrameB`.

## 6. Stoichiometric Balance Algebra
For every `REACTION <LHS> ⇄ <RHS>` in a `CONSERVE` block:
- Each chemical formula (e.g., `CO2`, `H2O`, `C6H12O6`, `CH4`, `O2`, `Fe2(SO4)3`) is parsed into its exact atomic composition vector $\mathbf{a}(\text{species}) \in \mathbb{Z}_{\ge 0}^{\text{Elements}}$.
- Static compilation enforces exact elemental conservation:
  $$\sum_{i \in \text{LHS}} \nu_i \, \mathbf{a}_i = \sum_{j \in \text{RHS}} \nu_j \, \mathbf{a}_j$$
- Any elemental imbalance (e.g., `CO2 + 2 H2 ⇄ CH4 + 2 H2O` missing 4 H atoms) is rejected at compile time with a plain-English atomic count breakdown.
