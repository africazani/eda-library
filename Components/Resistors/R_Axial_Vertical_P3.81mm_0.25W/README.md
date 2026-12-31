[English](README.md) | [فارسی](README.fa.md)

# Vertical axial resistor · 3.81 mm · 0.25W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_Vertical_P3.81mm_0.25W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_Vertical_P3.81mm_0.25W.PcbLib) · [3D model](STEP/R_Axial_Vertical_P3.81mm_0.25W.step) · [Compare sizes](../)

This 150 mil version shares its internal name with the smaller 100 mil version. The model name specifies a 6 mm long, 2.3 mm diameter body. The lead axes in STEP lie at X = -3.80952 and 0.0 mm. The height field is zero. Use the model and a real part for clearance checks.

## How to use this package

1. Stand the body upright with one lead returning down beside it. Check enclosure height. The lead centers must be 3.81 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_STAND` manually. The source file was `RES_STAND.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|3.81|
|STEP lead spacing|3.80952|
|Hole diameter|1.016|
|Top pad size|2.032 × 2.032|
|Model wire diameter|0.6|
|Bend radius at wire center|0.9|
|Inside and outside radii|0.6 / 1.2|

The radius describes the model. Check the permitted bend for the actual part. The center radius is the mean of the inner and outer arcs.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|0.0|0.0|
|2|2|3.81|0.0|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
