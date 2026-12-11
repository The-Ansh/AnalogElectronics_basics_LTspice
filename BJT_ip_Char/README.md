# BJT Input Characteristics (Common Emitter)

Simulates the input characteristics of an NPN BJT: base current I_B against base–emitter voltage V_BE, for several fixed collector–emitter voltages V_CE.

## Files
| File | Description |
|---|---|
| `BJT_ip_Char.asc` | LTspice schematic |
| `BJT_ip_Char.raw` | Simulation waveform data |
| `BJT_ip_Char.plt` | Saved plot settings |
| `BJT_ip_Char.log` | Simulation log |

## Circuit
Common-emitter configuration with no resistors:
- **Q1**: 2N2222 NPN transistor
- **V1**: base–emitter voltage source (V_BE), connected directly to the base
- **V2**: collector–emitter voltage source (V_CE), connected directly to the collector
- The emitter is grounded.
- Both sources are set to `0`; the sweep overrides them.

## Analysis
```
.dc V1 0 0.8 1m V2 0 10 5
```
- Inner sweep: V_BE from 0 to 0.8 V in 1 mV steps
- Outer sweep: V_CE = 0, 5 and 10 V (one curve each)

## How to Run
1. Open `BJT_ip_Char.asc` in LTspice.
2. Click **Run**.
3. Plot `Ib(Q1)`.
4. To identify the curves, use **View → Select Steps** (Shift+S) or place a cursor on a trace and use the up/down arrow keys.

## Expected Result
- Diode-like exponential curve, with conduction starting at V_BE ≈ 0.6–0.7 V.
- **V_CE = 0 V**: much larger I_B, because the base–collector junction is also forward biased (saturation).
- **V_CE = 5 V and 10 V**: nearly overlapping curves, because I_B depends only weakly on V_CE in the active region.

## Notes
- Using `.dc V1 0 0.8 1m V2 list 0.2 1 5 10` gives a clearer family of curves.
- Setting the y-axis to logarithmic shows I_B rising exponentially with V_BE as a straight line.
