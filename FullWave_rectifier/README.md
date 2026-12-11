# Full-Wave Bridge Rectifier

Simulates a four-diode bridge rectifier, which converts both half-cycles of an AC input into a unidirectional output.

## Files
| File | Description |
|---|---|
| `FullWave_rectifier.asc` | LTspice schematic |
| `FullWave_rectifier.raw` | Simulation waveform data |
| `FullWave_rectifier.plt` | Saved plot settings |
| `FullWave_rectifier.log` | Simulation log |

## Circuit
- **V1**: sinusoidal source, `SINE(0 10 50)` (0 V offset, 10 V peak, 50 Hz)
- **D1–D4**: diodes in a bridge configuration
- **R1**: 1 kΩ load resistor across the bridge output

In each half-cycle, two diodes conduct in series, so current always flows through R1 in the same direction.

## Analysis
```
.tran 0 .1 0 0.0001
```
Transient analysis for 100 ms (5 cycles of 50 Hz).

## How to Run
1. Open `FullWave_rectifier.asc` in LTspice.
2. Click **Run**.
3. Plot `I(R1)`. If it appears negative, plot `-I(R1)`, because the sign depends on R1's pin orientation.
4. For a voltage plot, ground one output node of the bridge and plot the other, together with the input `V(inp)-V(inn)`.

## Expected Result
- Both half-cycles appear as positive "humps" at the output.
- The output frequency is 100 Hz (twice the input).
- Peak output is about 10 − 1.4 = 8.6 V (8.6 mA through 1 kΩ), because there are two diode drops in the conduction path.
- Short zero-current gaps (a dead zone) appear near each zero crossing, where the input is below about 1.4 V.

## Notes
- With a 1 V peak input, the bridge barely conducts (µA-level spikes), because the input must exceed two diode drops.
- Optional: add a capacitor (e.g., 100 µF) across R1 to obtain filtered DC with ripple.
