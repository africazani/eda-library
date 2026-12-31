[English](README.md) | [فارسی](README.fa.md)

# HW-411 · LM2596S-ADJ

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `LM2596S_DCDC_Module`

[First-time setup and troubleshooting](../../../Library-Info/README.md) · [Compare boards](../)

The HW-411 step-down board uses four terminals on a 40.2 × 17.6 mm rectangle. The mounted model has one straight pin and a 2.5 mm spacer per terminal.

## Fit check

Compare the printed labels with pads 1 and 2 (IN+, IN−) and 3 and 4 (OUT+, OUT−). Center distances are 17.6 mm from pad 1 to 2 and 40.2 mm from 1 to 3. Check access to the adjustment screw.

## Install this board

1. Download the [symbol](Schematic/LM2596S_DCDC_Module.SchLib) and [footprint library](Footprint/LM2596S_DCDC_Module.PcbLib). Place `LM2596S_DCDC_Module` in the schematic. Use only one copy of the symbol if you already installed the shared library.
2. Select the exact footprint below. A header is the strip of pins joining the module to the main board. Z=0 marks the surface from which the model measures height.
3. Before updating the PCB, match pad 1 and the other signals to the physical board. After transfer, inspect the connectors and space above and below the board in 3D.

|Altium footprint|Embedded STEP|Orientation and reference plane Z=0|Library height (mm)|
|---|---|---|---|
|`LM2596S_HW411_Module`|[LM2596S_DCDC_Module_Headers.step](STEP/LM2596S_DCDC_Module_Headers.step)|Straight pins, bottom of spacer|14.66|

[NoHeaders model](STEP/LM2596S_DCDC_Module_NoHeaders.step) shows the board without pins. Its origin is the underside of the module PCB. It has no separate footprint. Swapping it into the mounted layout can shift the apparent height.

**Assembly** The pins go through holes in the host board (THT). Suitability for hand soldering or automatic placement has not been established.

## Pin and pad map

All dimensions are in millimeters. X and Y are measured from the footprint origin. Negative values are positions on the opposite side of zero. Signal names come from matching symbol pin numbers. Model files were compared with the embedded copies. Check actual fit and opening in Altium before production.

### LM2596S_HW411_Module

|Pad|Signal|X|Y|Top pad size|Hole diameter|
|---|---|---:|---:|---|---:|
|1|`IN+`|-20.1|8.8|2.3 × 2.3|1.1|
|2|`IN-`|-20.1|-8.8|2.3 × 2.3|1.1|
|3|`OUT+`|20.1|8.8|2.3 × 2.3|1.1|
|4|`OUT-`|20.1|-8.8|2.3 × 2.3|1.1|

[Manufacturer reference for the chip or board](https://www.ti.com/product/LM2596). Dimensions come from the supplied library files.
