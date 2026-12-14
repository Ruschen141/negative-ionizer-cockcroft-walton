# Negative ionizer: Cockcroft–Walton high-voltage multiplier

Course project for High Voltage Engineering (Sakarya University, Electrical and Electronics Engineering, fall 2025). I designed, simulated and built a mains-powered negative air ionizer. It is based on a Cockcroft–Walton diode–capacitor voltage multiplier, which produces a high negative DC voltage for corona discharge at a needle electrode.

## What was done

1. **Design and simulation**
   - Drew the multiplier ladder (clamp + rectifier stages) in Proteus.
   - Modelled it in Simulink (Simscape Electrical) to check the output level. The simulated output was about **−10.7 kV** DC (screenshot below).
2. **Component selection**
   - 33 × 1N4007 diodes
   - 33 × 100 nF / 630 V polyester film capacitors
   - 3 × 3.3 MΩ output resistors, which limit the current to the electrode
   - 100 mA glass fuse with PCB holder
   - 2-pin terminal block
3. **PCB.** Single-sided layout in Proteus ARES, on a 10 × 20 cm copper-clad board.
4. **Fabrication**
   - Toner transfer with an iron; touch-up with a marker.
   - Etched in hydrogen peroxide + hydrochloric acid, with gloves and ventilation.
   - Hand-drilled, assembled and soldered.
5. **Cost.** About 975 TL in materials and labour, which comes to roughly 1200 TL with a 20 % margin.

## Files

| Path | Content |
|---|---|
| `design/negative_ionizer.pdsprj` | Proteus 8 project (schematic + PCB layout) |
| `design/copper_layer.pdf` / `.svg` | 1:1 copper artwork used for toner transfer |
| `simulation/negative_ionizer.slx` | Simulink / Simscape Electrical model |
| `images/` | Schematic, PCB layout, Simulink model and copper artwork screenshots |

## Schematic

![](images/schematic_part1.png)
![](images/schematic_part2.png)

## Simulation

![](images/simulink_model.png)

## PCB

![](images/pcb_layout.png)
![](images/copper_layer.png)

## Safety

This circuit runs directly from mains and its output reaches several kilovolts. The capacitors stay charged after power is removed. Only build or operate it with proper insulation, an enclosure, and a discharge procedure.
