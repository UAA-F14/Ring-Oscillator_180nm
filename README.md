# Quadrature Ring Oscillator 130-180 nm (100 MHz)

Quadrature Ring Oscillator is a circuit that generates two square wave signals with a 90-degree phase difference. It is commonly used in applications such as clock generation, signal processing, and communication systems.

![alt text](src/README/image-1.png)

# Parameters

**Corner:**
- **TT_TT_TV:** Corner TT, Temperatura: 25°, Voltaje:1.8V
- **FF_HT_LV:** Corner FF, Temperatura:100°, Voltaje:1.62V
- **FF_LT_HV:** Corner FF, Temperatura:0°, Voltaje:1.98V
- **SS_HT_LV:** Corner SS, Temperatura:100°, Voltaje:1.62V
- **SS_LT_HV:** Corner SS, Temperatura:0°, Voltaje:1.98V

Expected parameters for the Quadrature Ring Oscillator are as follows:
| Parameter         | Min.  | Typ   | Max   | Units | 
| :---              | :---  | :---  | :---    | :--- |
| Frequency         | 50    | 100   | 200   | MHz |
| Duty Cycle        | 48    | 50    | 52    |% |
| Trise             | 40p   | 45p   | 50p   |s |
| Tfall             | 40p   | 45p   | 50p   |s |
| Trise/Tfall       | 0.9   | 1     | 1.1   |NA |
| Phase              | 88    | 90    | 92    | degrees |

# Circuit Design - Cadence
![Schematic](src/README/image.png)
# Circuit Layout - Cadence
![Layout](src/README/Layout.jpeg)
## PCB - Breakout Board

A breakout board was designed in KiCad to test the oscillator if the chip is fabricated with DIP-40 and DIP-20 versions. The breakout board provides access to the oscillator's power and output pins, allowing for easy connection to lab equipment for testing and measurement.

Once the die is packaged, the IC can be mounted on this board, giving access to its power and output pins for lab measurements.

> **Note:** The rise and fall time targets refer to on-chip simulation. Measurements at the board will also include the loading of the pads, package, PCB traces and probes, so slower edges are expected.

<table>
  <tr>
    <th align="center">Schematic Render</th>
    <th align="center">PCB 3D Render</th>
    <th align="center">Top Copper</th>
  </tr>
  <tr>
    <td align="center">
      <img src="BreakoutBoard/exports/PCB_schematic.png" width="280" alt="KiCad schematic">
    </td>
    <td align="center">
      <img src="BreakoutBoard/exports/PCB_3D.png" width="280" alt="KiCad PCB 3D render">
    </td>
    <td align="center">
      <img src="BreakoutBoard/exports/PCB_top.svg" width="280" alt="Top copper routing">
    </td>
  </tr>
</table>

## Directory structure
```
├── BreakoutBoard
│   ├── BreakoutBoard.kicad_pcb
│   ├── BreakoutBoard.kicad_pro
│   ├── BreakoutBoard.kicad_sch
│   └── sym-lib-table
├── Cadence
│   ├── Oscilator
│   │   ├── Buffer
│   │   │   ├── data.dm
│   │   │   ├── layout
│   │   │   ├── schematic
│   │   │   └── symbol
│   │   ├── data.dm
│   │   ├── Inverter
│   │   │   ├── data.dm
│   │   │   ├── layout
│   │   │   ├── schematic
│   │   │   └── symbol
│   │   ├── Inverter_small
│   │   │   ├── layout
│   │   │   ├── schematic
│   │   │   └── symbol
│   │   └── Oscilator
│   │       ├── layout
│   │       └── schematic
│   └── sims_180
│       ├── cdsinfo.tag
│       ├── data.dm
│       └── tb_oscillator
│           └── schematic
├── README.md
└── Xport.py
```
- `BreakoutBoard/` — KiCad design of the breakout board
- `Output_SE.kicad_sch` / `.kicad_pcb` / `.kicad_pro` — KiCad design for single-ended output
- `Output_Diff.kicad_sch` / `.kicad_pcb` / `.kicad_pro` — KiCad design for differential output
- `Cadence/Oscilator/` — Schematics, symbols and layouts of the oscillator cells
- `Cadence/sims_180/` — Testbench for the 180 nm simulations
- `Xport.py` — Python script for exporting KiCad files to images and PDFs


## Credit
Built as coursework with 
- [Joshua Máynez](https://www.linkedin.com/in/joshua-maynez/)
- [Kevin Lara (Gyonyu)](https://github.com/Gyonyu) 
- [Das Reyes (DasReyxr)](https://github.com/DasReyxr) 
- [Iker Garcia (IKGB105)](https://github.com/IKGB105)


## Template
```
mkdir code design doc scripts sim src
```

```
tree >> README.md
```
