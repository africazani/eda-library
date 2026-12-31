[English](README.md) | [فارسی](README.fa.md)

# Horizontal axial resistor · 10.16 mm · 0.25W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_P10.16mm_0.25W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_P10.16mm_0.25W.PcbLib) · [3D model](STEP/R_Axial_P10.16mm_0.25W.step) · [Compare sizes](../)

The library height is 5.33 mm. The bend centers are at X = ±4.58 mm, so the formed pitch is 2 × (4.58 + 0.5) = 10.16 mm.

## How to use this package

1. Lay the body parallel to the board. Check that the body and bends fit between the holes. The lead centers must be 10.16 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_1/4W` manually. The source file was `RES_0.25W.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|10.16|
|STEP lead spacing|10.16|
|Hole diameter|1.016|
|Top pad size|2.032 × 2.032|
|Model wire diameter|0.6|
|Bend radius at wire center|0.5|
|Inside and outside radii|0.2 / 0.8|

The radius describes the model. Check the permitted bend for the actual part. The center radius comes from the toroidal surface.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|0|0|
|2|2|10.16|0|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
