[English](README.md) | [فارسی](README.fa.md)

# microSD · SPI · 74LVC125A + AMS1117-3.3

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `MicroSD_Card_Adapter`

[First-time setup and troubleshooting](../../../Library-Info/README.md) · [Compare boards](../)

The SPI card adapter lies parallel to the host PCB. Its straight male header sits under the board in one row of six pins at 2.54 mm pitch.

## Fit check

Check the ends of the row, CS on 1 and GND on 6. Leave space to insert and remove the card. Another local symbol revision assigns a different electrical type to MISO. Review pin 4 before the electrical rules check (ERC).

## Install this board

1. Download the [symbol](Schematic/MicroSD_Card_Adapter.SchLib) and [footprint library](Footprint/MicroSD_Card_Adapter.PcbLib). Place `MicroSD_Card_Adapter` in the schematic. Use only one copy of the symbol if you already installed the shared library.
2. Select the exact footprint below. A header is the strip of pins joining the module to the main board. Z=0 marks the surface from which the model measures height.
3. Before updating the PCB, match pad 1 and the other signals to the physical board. After transfer, inspect the connectors and space above and below the board in 3D.

|Altium footprint|Embedded STEP|Orientation and reference plane Z=0|Library height (mm)|
|---|---|---|---|
|`MicroSD_Adapter_6P_Header`|[MicroSD_Card_Adapter_Headers.step](STEP/MicroSD_Card_Adapter_Headers.step)|Male header, seating plane|5.95|

[NoHeaders model](STEP/MicroSD_Card_Adapter_NoHeaders.step) shows the board without pins. Its origin is the underside of the module PCB. It has no separate footprint. Swapping it into the mounted layout can shift the apparent height.

**Assembly** The pins go through holes in the host board (THT). Suitability for hand soldering or automatic placement has not been established.

## Pin and pad map

All dimensions are in millimeters. X and Y are measured from the footprint origin. Negative values are positions on the opposite side of zero. Signal names come from matching symbol pin numbers. Model files were compared with the embedded copies. Check actual fit and opening in Altium before production.

### MicroSD_Adapter_6P_Header

|Pad|Signal|X|Y|Top pad size|Hole diameter|
|---|---|---:|---:|---|---:|
|1|`CS`|18.05|6.15|1.7 × 1.7|1.0|
|2|`SCK`|18.05|3.61|1.7 × 1.7|1.0|
|3|`MOSI`|18.05|1.07|1.7 × 1.7|1.0|
|4|`MISO`|18.05|-1.47|1.7 × 1.7|1.0|
|5|`VCC`|18.05|-4.01|1.7 × 1.7|1.0|
|6|`GND`|18.05|-6.55|1.7 × 1.7|1.0|
