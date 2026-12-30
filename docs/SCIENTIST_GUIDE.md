# SEPAS Scientist Guide (10-Minute Zero-Coding Introduction)

You do **not** need to know Python, C++, or MATLAB to write, audit, and run a SEPAS model. A SEPAS file reads like a structured laboratory notebook where every physical law holds at the same time.

## 1. Declare Your Quantities (`◎` or `@`)
Start a model with `REALM <Name>`, then list every measurable quantity (called a **Sep**) with its natural units and how it behaves:

```sepas
REALM   Greenhouse_Bench
  ◎ Sunlight       in watts per m2      sensed live 300 ± 10
  ◎ Lamp_Power     in watts per m2      tunable 0 to 400
  ◎ Total_Light    in watts per m2      derived
```

## 2. Connect Reality (`PACT` and `SWAY`)
- Use `PACT` with `≡` (or `===`) for exact simultaneous laws (`Total_Light ≡ Sunlight + Lamp_Power`).
- Use `SWAY` with `↗` (`~+>`) or `↘` (`~->`) for directional influences, transport lags (`lagged 12 minutes ⤺`), or empirical datasets (`learned from trials.csv`).
- Use `CONSERVE REACTION` for chemical stoichiometry—SEPAS checks atomic balance automatically before anything runs.

## 3. Set Hard Safety Limits (`WALL` / `⊘`)
List everything that **must never happen**:
```sepas
  WALL
    ⊘ Total_Light above 650 watts per m2   because leaf_scorch_limit
```
SEPAS never silently violates a `WALL`. If your constraints conflict, SEPAS emits a plain-English **Strain Report** showing which law conflicted, by how much (in your own units), and how to fix it.

## 4. State Desired Harmony (`STASIS` / `✦`)
Tell SEPAS what equilibrium you want (`primary` takes precedence over `secondary`):
```sepas
  STASIS
    ✦ Total_Light   held near 450 watts per m2   primary
    ✦ Lamp_Power    minimized                    secondary
```

## 5. Run, Explain, Prove, and Explore
- `sepas check model.sepas` — Verify units, frames, and atomic balance.
- `sepas settle model.sepas` — Compute equilibrium with `±` uncertainty bands.
- `sepas explain model.sepas` — Generate a publication-ready plain-English + LaTeX summary.
- `sepas prove model.sepas` — Issue a formal Wall Proof Certificate.
- `sepas studio model.sepas` — Open interactive sliders and the live Phenomenon Graph in your browser.
