[English](README.md) | [فارسی](README.fa.md)

# ESP32-DevKitC V4 · ESP32-WROOM-32U

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `ESP32-DevKitC-38P`

[First-time setup and troubleshooting](../../../Library-Info/README.md) · [Compare boards](../)

This development board uses two 19-pin rows with 2.54 mm pitch and 25.40 mm between rows. Check for Micro-USB and an external antenna connector.

## Fit check

Check pad 1 (3V3) and pad 20 (GND) at the same end of opposite rows. Leave room for the USB plug and antenna cable. A similar board with a different pin count needs its own layout.

## Install this board

1. Download the [symbol](Schematic/ESP32-WROOM-32U_DevKitC-38P.SchLib) and [footprint library](Footprint/ESP32-WROOM-32U_DevKitC-38P.PcbLib). Place `ESP32-DevKitC-38P` in the schematic. Use only one copy of the symbol if you already installed the shared library.
2. Select the exact footprint below. A header is the strip of pins joining the module to the main board. Z=0 marks the surface from which the model measures height.
3. Before updating the PCB, match pad 1 and the other signals to the physical board. After transfer, inspect the connectors and space above and below the board in 3D.

|Altium footprint|Embedded STEP|Orientation and reference plane Z=0|Library height (mm)|
|---|---|---|---|
|`ESP32-DevKitC-38P_Header`|[ESP32-WROOM-32U_DevKitC-38P_Headers.step](STEP/ESP32-WROOM-32U_DevKitC-38P_Headers.step)|Male header, seating plane|7.35|

[NoHeaders model](STEP/ESP32-WROOM-32U_DevKitC-38P_NoHeaders.step) shows the board without pins. Its origin is the underside of the module PCB. It has no separate footprint. Swapping it into the mounted layout can shift the apparent height.

**Assembly** The pins go through holes in the host board (THT). Suitability for hand soldering or automatic placement has not been established.

## Pin and pad map

All dimensions are in millimeters. X and Y are measured from the footprint origin. Negative values are positions on the opposite side of zero. Signal names come from matching symbol pin numbers. Model files were compared with the embedded copies. Check actual fit and opening in Altium before production.

### ESP32-DevKitC-38P_Header

|Pad|Signal|X|Y|Top pad size|Hole diameter|
|---|---|---:|---:|---|---:|
|1|`3V3`|22.86|12.7|1.7 × 1.7|1.0|
|2|`EN`|20.32|12.7|1.7 × 1.7|1.0|
|3|`VP/IO36`|17.78|12.7|1.7 × 1.7|1.0|
|4|`VN/IO39`|15.24|12.7|1.7 × 1.7|1.0|
|5|`IO34`|12.7|12.7|1.7 × 1.7|1.0|
|6|`IO35`|10.16|12.7|1.7 × 1.7|1.0|
|7|`IO32`|7.62|12.7|1.7 × 1.7|1.0|
|8|`IO33`|5.08|12.7|1.7 × 1.7|1.0|
|9|`IO25`|2.54|12.7|1.7 × 1.7|1.0|
|10|`IO26`|0.0|12.7|1.7 × 1.7|1.0|
|11|`IO27`|-2.54|12.7|1.7 × 1.7|1.0|
|12|`IO14`|-5.08|12.7|1.7 × 1.7|1.0|
|13|`IO12`|-7.62|12.7|1.7 × 1.7|1.0|
|14|`GND`|-10.16|12.7|1.7 × 1.7|1.0|
|15|`IO13`|-12.7|12.7|1.7 × 1.7|1.0|
|16|`SD2/IO9`|-15.24|12.7|1.7 × 1.7|1.0|
|17|`SD3/IO10`|-17.78|12.7|1.7 × 1.7|1.0|
|18|`CMD/IO11`|-20.32|12.7|1.7 × 1.7|1.0|
|19|`5V`|-22.86|12.7|1.7 × 1.7|1.0|
|20|`GND`|22.86|-12.7|1.7 × 1.7|1.0|
|21|`IO23`|20.32|-12.7|1.7 × 1.7|1.0|
|22|`IO22`|17.78|-12.7|1.7 × 1.7|1.0|
|23|`TX/IO1`|15.24|-12.7|1.7 × 1.7|1.0|
|24|`RX/IO3`|12.7|-12.7|1.7 × 1.7|1.0|
|25|`IO21`|10.16|-12.7|1.7 × 1.7|1.0|
|26|`GND`|7.62|-12.7|1.7 × 1.7|1.0|
|27|`IO19`|5.08|-12.7|1.7 × 1.7|1.0|
|28|`IO18`|2.54|-12.7|1.7 × 1.7|1.0|
|29|`IO5`|0.0|-12.7|1.7 × 1.7|1.0|
|30|`IO17`|-2.54|-12.7|1.7 × 1.7|1.0|
|31|`IO16`|-5.08|-12.7|1.7 × 1.7|1.0|
|32|`IO4`|-7.62|-12.7|1.7 × 1.7|1.0|
|33|`IO0`|-10.16|-12.7|1.7 × 1.7|1.0|
|34|`IO2`|-12.7|-12.7|1.7 × 1.7|1.0|
|35|`IO15`|-15.24|-12.7|1.7 × 1.7|1.0|
|36|`SD1/IO8`|-17.78|-12.7|1.7 × 1.7|1.0|
|37|`SD0/IO7`|-20.32|-12.7|1.7 × 1.7|1.0|
|38|`CLK/IO6`|-22.86|-12.7|1.7 × 1.7|1.0|

[Manufacturer reference for the chip or board](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html). Dimensions come from the supplied library files.
