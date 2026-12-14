# Negative air ionizer: 33-diode Cockcroft–Walton multiplier

A mains-powered high-voltage source for corona ion generation, taken from calculation through simulation to a hand-built PCB that was measured at ≈ 9.8 kV.
- Course project, High Voltage Engineering, Sakarya University EEE (Dec 2025)
- **Full technical report: [docs/report.pdf](docs/report.pdf)**

## Key results

| | |
|---|---|
| Input | 230 V<sub>rms</sub>, 50 Hz mains, 100 mA fuse |
| Multiplier | 33 × 1N4007, 33 × 100 nF / 630 V film (≈ 16.5 CW stages) |
| Ideal no-load output | −N·V<sub>p</sub> = −10.73 kV |
| Simulated output (Simulink / Simscape Electrical) | **−10.69 kV**, within 0.2 % of the value corrected for diode drop |
| **Measured output (prototype)** | **≈ 9.8 kV**: 91 % of ideal and 92 % of simulated. Equivalent to ≈ 1.5 µA total load in the model, or to a supply of ≈ 210 V<sub>rms</sub> at no load |
| Estimated output at 5 µA corona current | ≈ −7.6 kV, ≈ 144 V<sub>pp</sub> ripple (equivalent source resistance ≈ 626 MΩ) |
| PCB | Single-sided, 10 × 20 cm, laid out in Proteus ARES, toner transfer + H<sub>2</sub>O<sub>2</sub>/HCl etch |

![Estimated regulation](images/regulation.png)

## What the report covers

- **Operating principle.** How corona generates negative ions, and how each clamp + peak-rectifier stage of a Cockcroft–Walton ladder adds V<sub>p</sub>.
- **Component stress.** Diodes run at 72 % of V<sub>RRM</sub> at high line. Ladder capacitors run at **114 % of their 630 V rating** at high line, so they need to change to 1 kV parts.
- **Load regulation and ripple.** Uses the classical CW model (Kuffel et al.) and gives a table from 0 to 10 µA.
- **Current limiting and stored energy.** About 17 µA short-circuit current and about 0.67 J stored in the ladder.
- **PCB clearance.** About 3.6 mm between rungs at high line, per IPC-2221B B2.
- **Simulation and measurement.** Simulink gave 10.69 kV and the prototype measured ≈ 9.8 kV. The report breaks down the 0.93 kV difference using the source-resistance model.
- **Design review for revision 2.** Capacitor rating, HV-rated output resistors, bleeder resistors, a full load characterisation, enclosure.

## Repository

| Path | Content |
|---|---|
| `docs/report.pdf` | Technical report |
| `design/negative_ionizer.pdsprj` | Proteus 8 project: schematic and PCB |
| `design/copper_layer.pdf`, `.svg` | 1:1 copper artwork for toner transfer |
| `simulation/negative_ionizer.slx` | Simulink / Simscape Electrical model |
| `images/` | Schematic, layout, simulation and regulation figures |

| Schematic (first half) | PCB layout |
|---|---|
| ![](images/schematic_part1.png) | ![](images/pcb_layout.png) |

## Safety

The circuit is not isolated from the mains, and its output reaches several kilovolts. The capacitors keep their charge after the plug is removed. Build or operate it only inside an insulating enclosure, and always discharge it before handling.
