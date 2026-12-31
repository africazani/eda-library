[English](README.md) | [فارسی](README.fa.md)

# Tiny RTC · DS1307 + AT24C32

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `TinyRTC_DS1307_ComponentsUp` · `TinyRTC_DS1307_BatteryUp`

[First-time setup and troubleshooting](../../../Library-Info/README.md) · [Compare boards](../)

This clock board has two rows of 7 and 5 pins at 2.54 mm pitch. Choose which face must remain accessible. BatteryUp exposes the cell. ComponentsUp puts the holder underneath, so check the gap below the module.

## Fit check

Check BAT on pad 1. Its X coordinate changes from −6.56 to +6.56 mm between footprints. Select the matching footprint when you flip the board. Rotating the 3D body alone leaves the pads unchanged.

## Install this board

1. Download the [symbol](Schematic/DS1307_TinyRTC_Module.SchLib) and [footprint library](Footprint/DS1307_TinyRTC_Module.PcbLib). Place `TinyRTC_DS1307` in the schematic. Use only one copy of the symbol if you already installed the shared library.
2. Select the exact footprint below. A header is the strip of pins joining the module to the main board. Z=0 marks the surface from which the model measures height.
3. Before updating the PCB, match pad 1 and the other signals to the physical board. After transfer, inspect the connectors and space above and below the board in 3D.

|Altium footprint|Embedded STEP|Orientation and reference plane Z=0|Library height (mm)|
|---|---|---|---|
|`TinyRTC_DS1307_BatteryUp`|[DS1307_TinyRTC_Module_Headers_BatteryUp.step](STEP/DS1307_TinyRTC_Module_Headers_BatteryUp.step)|Battery up, plastic header seat (default)|7.8|
|`TinyRTC_DS1307_ComponentsUp`|[DS1307_TinyRTC_Module_Headers.step](STEP/DS1307_TinyRTC_Module_Headers.step)|Components up, battery below, holder seat|7.0|

[NoHeaders model](STEP/DS1307_TinyRTC_Module_NoHeaders.step) shows the board without pins. Its origin is the underside of the module PCB. It has no separate footprint. Swapping it into the mounted layout can shift the apparent height.

**Assembly** The pins go through holes in the host board (THT). Suitability for hand soldering or automatic placement has not been established.

## Pin and pad map

All dimensions are in millimeters. X and Y are measured from the footprint origin. Negative values are positions on the opposite side of zero. Signal names come from matching symbol pin numbers. Model files were compared with the embedded copies. Check actual fit and opening in Altium before production.

### TinyRTC_DS1307_BatteryUp

|Pad|Signal|X|Y|Top pad size|Hole diameter|
|---|---|---:|---:|---|---:|
|1|`BAT`|-6.56|12.15|1.7 × 1.7|1.0|
|2|`GND`|-4.02|12.15|1.7 × 1.7|1.0|
|3|`VCC`|-1.48|12.15|1.7 × 1.7|1.0|
|4|`SDA`|1.06|12.15|1.7 × 1.7|1.0|
|5|`SCL`|3.6|12.15|1.7 × 1.7|1.0|
|6|`DS`|6.14|12.15|1.7 × 1.7|1.0|
|7|`SQ`|8.68|12.15|1.7 × 1.7|1.0|
|8|`GND`|-5.29|-12.37|1.7 × 1.7|1.0|
|9|`VCC`|-2.75|-12.37|1.7 × 1.7|1.0|
|10|`SDA`|-0.21|-12.37|1.7 × 1.7|1.0|
|11|`SCL`|2.33|-12.37|1.7 × 1.7|1.0|
|12|`DS`|4.87|-12.37|1.7 × 1.7|1.0|

### TinyRTC_DS1307_ComponentsUp

|Pad|Signal|X|Y|Top pad size|Hole diameter|
|---|---|---:|---:|---|---:|
|1|`BAT`|6.56|12.15|1.7 × 1.7|1.0|
|2|`GND`|4.02|12.15|1.7 × 1.7|1.0|
|3|`VCC`|1.48|12.15|1.7 × 1.7|1.0|
|4|`SDA`|-1.06|12.15|1.7 × 1.7|1.0|
|5|`SCL`|-3.6|12.15|1.7 × 1.7|1.0|
|6|`DS`|-6.14|12.15|1.7 × 1.7|1.0|
|7|`SQ`|-8.68|12.15|1.7 × 1.7|1.0|
|8|`GND`|5.29|-12.37|1.7 × 1.7|1.0|
|9|`VCC`|2.75|-12.37|1.7 × 1.7|1.0|
|10|`SDA`|0.21|-12.37|1.7 × 1.7|1.0|
|11|`SCL`|-2.33|-12.37|1.7 × 1.7|1.0|
|12|`DS`|-4.87|-12.37|1.7 × 1.7|1.0|

[Manufacturer reference for the chip or board](https://www.analog.com/en/products/ds1307.html). Dimensions come from the supplied library files.
