# SEPAS Domain Cookbook

## Pattern 1: Coupled Multi-Realm Systems (`BRIDGE` / `⇌`)
Model thermal and electrical subsystems separately, then couple them at their shared physical boundary:
```sepas
BRIDGE
  Orbital_Radiator_Deck.Radiator_Heat   ⇌   Orbital_Power_Bus.Waste_Heat
```
See `examples/04_orbital_swarm_thermal.sepas`.

## Pattern 2: Bounded Empirical AI Sways (`learned from`)
Attach an experimental CSV directly to a `SWAY` while keeping hard physical `WALL`s and `PACT`s active:
```sepas
SWAY
  Reactor_Temp   ↗   Insulin_Yield   learned from data/insulin_yield_trials.csv within 5 to 55
```
If the operating point drifts outside the CSV's feature hull, SEPAS expands epistemic uncertainty and raises an Epistemic Strain Warning without ever crossing a `WALL`. See `examples/01_lunar_greenhouse.sepas` and `examples/02_cell_free_insulin.sepas`.

## Pattern 3: Stoichiometric Chemical Plants (`CONSERVE REACTION`)
```sepas
CONSERVE
  REACTION   CO2 + 4 H2   ⇄   CH4 + 2 H2O   rate CH4_Output_Rate
```
Elemental balance is verified statically before execution. See `examples/03_martian_sabatier_isru.sepas`.

## Pattern 4: Smooth Regime Transitions (`PASS` / `⫶`)
Avoid chattering around thresholds by specifying `across transition width`:
```sepas
PASS
  Slip_Margin below 1.0 newtons   across transition width 0.2 newtons   ⫶   Micro_Slip_Guard
    Actuator_Torque   boosts   Grip_Force
```
See `examples/06_bioelectronic_prosthetic.sepas`.

## Pattern 5: Declarative Stress Testing (`PROBE` / `WHAT IF`)
Embed failure-mode assertions directly in the `.sepas` file and run `sepas test examples/`:
```sepas
PROBE Lunar_Night_Survival
  WHAT IF Solar_Flux is 0 watts per m2
  EXPECT Cabin_Oxygen above 19.5 percent
  EXPECT no wall violated
```
