[English](README.md) | [فارسی](README.fa.md)

# PCM5102A · I²S stereo DAC

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `PCM5102A_DAC_Module`

[First-time setup and troubleshooting](../../../Library-Info/README.md) · [Compare boards](../)

This stereo digital-to-analog converter uses a 3.5 mm jack and two groups of pins at 2.54 mm pitch. J1 uses pads 1–9 and J2 uses 10–15.

## Fit check

Check VIN on pad 10 and SCK on 15 before placing the two groups. Allow room for the plug body beyond the jack. Pad 1 is labelled LROUT in the source symbol. Compare it with the marking on your board.

## Install this board

1. Download the [symbol](Schematic/PCM5102A_DAC_Module.SchLib) and [footprint library](Footprint/PCM5102A_DAC_Module.PcbLib). Place `PCM5102A_DAC_Module` in the schematic. Use only one copy of the symbol if you already installed the shared library.
2. Select the exact footprint below. A header is the strip of pins joining the module to the main board. Z=0 marks the surface from which the model measures height.
3. Before updating the PCB, match pad 1 and the other signals to the physical board. After transfer, inspect the connectors and space above and below the board in 3D.

|Altium footprint|Embedded STEP|Orientation and reference plane Z=0|Library height (mm)|
|---|---|---|---|
|`PCM5102A_DAC_Module_Header`|[PCM5102A_DAC_Module_Headers.step](STEP/PCM5102A_DAC_Module_Headers.step)|Male header, seating plane|9.4|

[NoHeaders model](STEP/PCM5102A_DAC_Module_NoHeaders.step) shows the board without pins. Its origin is the underside of the module PCB. It has no separate footprint. Swapping it into the mounted layout can shift the apparent height.

**Assembly** The pins go through holes in the host board (THT). Suitability for hand soldering or automatic placement has not been established.

## Pin and pad map

All dimensions are in millimeters. X and Y are measured from the footprint origin. Negative values are positions on the opposite side of zero. Signal names come from matching symbol pin numbers. Model files were compared with the embedded copies. Check actual fit and opening in Altium before production.

### PCM5102A_DAC_Module_Header

|Pad|Signal|X|Y|Top pad size|Hole diameter|
|---|---|---:|---:|---|---:|
|1|`LROUT`|-12.36|-7.0|1.7 × 1.7|1.0|
|2|`AGND`|-9.82|-7.0|1.7 × 1.7|1.0|
|3|`ROUT`|-7.28|-7.0|1.7 × 1.7|1.0|
|4|`AGND`|-4.74|-7.0|1.7 × 1.7|1.0|
|5|`A3V3`|-2.2|-7.0|1.7 × 1.7|1.0|
|6|`FMT`|0.34|-7.0|1.7 × 1.7|1.0|
|7|`XSMT`|2.88|-7.0|1.7 × 1.7|1.0|
|8|`DEMP`|5.42|-7.0|1.7 × 1.7|1.0|
|9|`FLT`|7.96|-7.0|1.7 × 1.7|1.0|
|10|`VIN`|14.31|6.335|1.7 × 1.7|1.0|
|11|`GND`|14.31|3.795|1.7 × 1.7|1.0|
|12|`LCK`|14.31|1.255|1.7 × 1.7|1.0|
|13|`DIN`|14.31|-1.285|1.7 × 1.7|1.0|
|14|`BCK`|14.31|-3.825|1.7 × 1.7|1.0|
|15|`SCK`|14.31|-6.365|1.7 × 1.7|1.0|

[Manufacturer reference for the chip or board](https://www.ti.com/product/PCM5102A). Dimensions come from the supplied library files.
