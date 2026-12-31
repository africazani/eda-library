[English](README.md) | [فارسی](README.fa.md)

# Horizontal axial resistor · 27.94 mm · 5W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_P27.94mm_5W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_P27.94mm_5W.PcbLib) · [3D model](STEP/R_Axial_P27.94mm_5W.step) · [Compare sizes](../)

This horizontal cement resistor uses two pads. The archived variant with an extra pad 0 is excluded. The lead axes in STEP lie at X = -13.97 and 13.97 mm. The height field is zero. Use the model and a real part for clearance checks.

## How to use this package

1. Lay the body parallel to the board. Check that the body and bends fit between the holes. The lead centers must be 27.94 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_5W` manually. The source file was `RES_5W.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|27.94|
|STEP lead spacing|27.94|
|Hole diameter|1.016|
|Top pad size|2.54 × 2.54|
|Model wire diameter|0.75|
|Bend radius at wire center|1.5|
|Inside and outside radii|1.125 / 1.875|

The radius describes the model. Check the permitted bend for the actual part. The center radius is the mean of the inner and outer arcs.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|0.0|0.0|
|2|2|27.94|0.0|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
