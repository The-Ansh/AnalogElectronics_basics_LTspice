# BJT Output Characteristics (Common Emitter)

Simulates the output characteristics of an NPN BJT: collector current I_C against collector–emitter voltage V_CE, for several fixed base currents I_B.

## Files
| File | Description |
|---|---|
| `BJT_op_Char.asc` | LTspice schematic |
| `BJT_op_Char.raw` | Simulation waveform data |
| `BJT_op_Char.plt` | Saved plot settings |
| `BJT_op_Char.log` | Simulation log |

## Circuit
Common-emitter configuration with no resistors:
- **Q1**: 2N2222 NPN transistor
- **I1**: DC current source driving the base, with its arrow pointing into the base (value `0`, overridden by the sweep)
- **V1**: collector–emitter voltage source (V_CE), connected directly to the collector
- The emitter is grounded.

## Analysis
```
.dc V1 0 10 10m I1 10u 50u 10u
```
- Inner sweep: V_CE from 0 to 10 V in 10 mV steps
- Outer sweep: I_B = 10, 20, 30, 40 and 50 µA (one curve each)

## How to Run
1. Open `BJT_op_Char.asc` in LTspice.
2. Click **Run**.
3. Plot `Ic(Q1)`.
4. To identify the curves, use **View → Select Steps** (Shift+S) or the cursor with the up/down arrow keys.

## Expected Result
| I_B | I_C (active region) | β ≈ I_C / I_B |
|---|---|---|
| 10 µA | ~2.0 mA | ~200 |
| 20 µA | ~4.0 mA | ~200 |
| 30 µA | ~5.9 mA | ~195 |
| 40 µA | ~7.8 mA | ~195 |
| 50 µA | ~9.7 mA | ~194 |

- **Saturation region** (V_CE ≲ 0.2 V): I_C rises steeply with V_CE.
- **Active region** (V_CE ≳ 0.3 V): I_C is nearly constant and set by β·I_B.
- **Early effect:** a slight upward slope of each curve with V_CE.

## Notes
- A current source must have a value (e.g., `0`) or LTspice reports "Missing current value".
- Optional: overlay a load line (e.g., V_CC = 10 V, R_C = 1 kΩ, from (10 V, 0) to (0, 10 mA)) to find the operating points.
