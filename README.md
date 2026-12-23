# 3.3 V Buck Regulator

A compact PCB design for converting a DC supply into a regulated 3.3 V output.
The board is based on the Texas Instruments TPS62162 fixed-output synchronous
buck converter and includes input protection and power-indication circuitry.

[Author](https://github.com/eledesigns)

## Preview

### Schematic

![Schematic](images/schematic.png)

### PCB

![PCB](images/pcb.png)

### 3D model

![3D model](images/3d-model.png)

## Key specifications

| Parameter | Design value |
| --- | --- |
| Output voltage | 3.3 V |
| Maximum output current | 1 A |
| Input voltage range | 3 V to 17 V |
| Buck converter | TPS62162DSG |
| Input surge protection | TVS1400DRV, 14 V working reverse voltage |
| Input fuse | 0805 fuse footprint |
| Input connector | 2-position screw terminal |
| Output connector | 3-position screw terminal |

The exact electrical ratings of passive components and the fuse must be
confirmed against the schematic and selected parts before fabrication or use.

## Main components

- **U1 — TPS62162DSG:** fixed 3.3 V, 1 A synchronous step-down converter
- **U2 — TVS1400DRV:** 14 V working-voltage surge protection device
- **F1:** input fuse
- **L1:** switching inductor
- **C1 and C2:** input/output capacitors
- **D1–D4, R1–R3:** indicator and protection/resistor circuits
- **J1:** 2-pin input screw terminal
- **J2:** 3-pin output screw terminal

## Repository layout

```text
hardware/       KiCad schematic, PCB, project, and DSN files
3d-models/     STEP models for board components
images/        Schematic, PCB, and 3D preview images
```

The main KiCad project is
[`hardware/3v3 regulator.kicad_pro`](hardware/3v3%20regulator.kicad_pro).
Open it with KiCad to view or edit the schematic and PCB.

## Opening the design

1. Install a current version of [KiCad](https://www.kicad.org/).
2. Open `hardware/3v3 regulator.kicad_pro`.
3. Review the schematic before changing or manufacturing the board.
4. Run the PCB Electrical Rules Checker and Design Rules Checker.
5. Open preferenences configer paths, set KICAD10_3DMODEL_DIR temporary to ../3d-models

No KiCad manufacturing outputs such as Gerbers, drill files, or a BOM are
included in this repository yet.

## Before fabrication

- Verify input and output polarity and terminal pin assignments.
- Replace generic component values in the schematic with manufacturer part
  numbers and ratings.
- Confirm that inductance, capacitance, fuse, TVS, and thermal dissipation meet
  the intended operating range.
- Review maximum current, trace width, copper area, and thermal design.
- Validate the board with a DRC/ERC pass and inspect the final copper layout.

> **Warning:** This board is a power electronics design. Incorrect polarity,
> an undersized fuse, unsuitable passive components, or excessive load current
> can damage the board or connected equipment.