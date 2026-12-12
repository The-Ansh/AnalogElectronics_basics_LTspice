# LTspice Simulations: Diodes and BJTs

A set of introductory analog electronics experiments simulated in **LTspice**. Each folder contains a ready-to-run schematic and a README explaining the circuit, the analysis, how to run it and what results to expect.

## Experiments

| # | Experiment | Folder | Analysis | What it shows |
|---|---|---|---|---|
| 1 | Diode I–V characteristics | [`DiodeIV`](DiodeIV/) | `.dc` | Forward conduction (~0.7 V knee) and reverse breakdown |
| 2 | Half-wave rectifier | [`HalfWave_rectifier`](HalfWave_rectifier/) | `.tran` | Only positive half-cycles pass to the load |
| 3 | Full-wave bridge rectifier | [`FullWave_rectifier`](FullWave_rectifier/) | `.tran` | Both half-cycles rectified, output at twice the input frequency |
| 4 | BJT input characteristics | [`BJT_ip_Char`](BJT_ip_Char/) | `.dc` (nested) | I_B vs V_BE for different V_CE (common emitter) |
| 5 | BJT output characteristics | [`BJT_op_Char`](BJT_op_Char/) | `.dc` (nested) | I_C vs V_CE for different I_B; saturation, active region, β |

## Requirements

- **LTspice**: free from [Analog Devices](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html), available for Windows and macOS.
- No extra model files are needed. The circuits use components from the standard LTspice library (1N4148, 2N2222, generic diode), and any custom model (e.g., `Dideal`) is defined by a `.model` directive inside the schematic.

## How to Run

1. Clone or download this repository:
   ```
   git clone <repository-url>
   ```
2. Open the `.asc` file in any experiment folder with LTspice.
3. Click **Run** (the running-man icon).
4. Click a wire or component pin to plot a voltage or current, or follow the plotting steps in that folder's README.

## Repository Structure

```
.
├── DiodeIV/
│   ├── DiodeIV.asc
│   └── README.md
├── HalfWave_rectifier/
│   ├── HalfWave_rectifier.asc
│   └── README.md
├── FullWave_rectifier/
│   ├── FullWave_rectifier.asc
│   └── README.md
├── BJT_ip_Char/
│   ├── BJT_ip_Char.asc
│   └── README.md
├── BJT_op_Char/
│   ├── BJT_op_Char.asc
│   └── README.md
└── README.md
```

Simulation outputs (`.raw`, `.log`, `.plt`, `.net`) are generated when you run a schematic and are not tracked in the repository.

## Useful LTspice Tips

- **Sweep a source:** use its instance name (e.g., `V1`), not a label: `.dc V1 -5 5 0.1`.
- **Every source needs a value**, even if a sweep overrides it. Set it to `0`, otherwise LTspice reports "Unknown parameter" or "Missing current value".
- **Identify stepped curves:** right-click the plot → **View → Select Steps** (Shift+S), or place a cursor on a trace and use the up/down arrow keys.
- **Change the x-axis variable:** right-click the x-axis and edit "Quantity Plotted" (e.g., plot against the diode voltage instead of the source voltage).
- **Limit currents:** use a series resistor with diodes so that currents stay in a realistic mA range.
