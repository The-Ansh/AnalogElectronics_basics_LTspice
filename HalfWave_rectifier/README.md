# Half-Wave Rectifier

Simulates a single-diode half-wave rectifier, which passes only the positive half-cycles of an AC input.

## Files
| File | Description |
|---|---|
| `HalfWave_rectifier.asc` | LTspice schematic |
| `HalfWave_rectifier.raw` | Simulation waveform data |
| `HalfWave_rectifier.plt` | Saved plot settings |
| `HalfWave_rectifier.log` | Simulation log |

## Circuit
- **V1**: sinusoidal source, `SINE(0 10 50)` (0 V offset, 10 V peak, 50 Hz)
- **D1**: diode in series with the load
- **R1**: 1 kΩ load resistor

## Analysis
```
.tran 0 .1 0 0.0001
```
Transient analysis for 100 ms (5 cycles of 50 Hz).

## How to Run
1. Open `HalfWave_rectifier.asc` in LTspice.
2. Click **Run**.
3. Plot the input voltage and the output voltage across R1 (or `I(R1)`).

## Expected Result
- The output follows the positive half-cycles of the input, reduced by about 0.7 V (one diode drop).
- The output is zero during the negative half-cycles.
- The output frequency is the same as the input (50 Hz).
- Peak output is about 10 − 0.7 = 9.3 V (9.3 mA through 1 kΩ).

## Notes
- If the input amplitude is near or below 0.7 V, the diode barely conducts and the output is close to zero.
- Optional: add a capacitor across R1 to see a smoothed DC output with ripple.
