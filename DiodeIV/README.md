# Diode I–V Characteristics

Simulates the current–voltage (I–V) characteristic of a PN junction diode, covering forward conduction and reverse breakdown.

## Files
| File | Description |
|---|---|
| `DiodeIV.asc` | LTspice schematic |
| `DiodeIV.raw` | Simulation waveform data (open in LTspice to view plots) |
| `DiodeIV.plt` | Saved plot settings (traces, axes) |
| `DiodeIV.log` | Simulation log (errors, warnings, run info) |

## Circuit
- **V1**: DC voltage source (value `0`, overridden by the sweep)
- **R1**: 1 kΩ series resistor, which limits the current to realistic (mA) levels
- **D1**: diode, using a custom model `Dideal`

```
.model Dideal D(Is=1e-14 N=1 Rs=0 BV=10 IBV=1m)
```
- `Is`, `N`: saturation current and ideality factor (the Shockley equation)
- `Rs=0`: no series resistance, so the diode is close to ideal
- `BV=10`, `IBV=1m`: reverse breakdown at 10 V

## Analysis
```
.dc V1 -15 15 0.01
```
This is a DC sweep of the source from −15 V to +15 V.

## How to Run
1. Open `DiodeIV.asc` in LTspice.
2. Click **Run**.
3. Plot `I(D1)`.
4. For the true diode I–V curve, set the x-axis to the voltage across the diode (e.g., `V(A)`, where `A` is the R1–D1 node) instead of V1.

## Expected Result
- **Forward bias:** negligible current until about 0.7 V, then an exponential rise.
- **Reverse bias:** approximately zero current (leakage only).
- **Breakdown:** a sharp increase in reverse current at about −10 V.

## Notes
- Without R1, the forward current becomes unrealistically large (amperes) and the curve turns linear because of series resistance.
- The library 1N4148 breaks down at about 100 V, so with a ±15 V sweep it shows no breakdown.
