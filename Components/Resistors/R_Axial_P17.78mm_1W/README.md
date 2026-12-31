[English](README.md) | [فارسی](README.fa.md)

# Horizontal axial resistor · 17.78 mm · 1W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_P17.78mm_1W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_P17.78mm_1W.PcbLib) · [3D model](STEP/R_Axial_P17.78mm_1W.step) · [Compare sizes](../)

The STEP name includes 1.2w. The 1 W label comes from the footprint. Check body size and rating independently. The lead axes in STEP lie at Y = -2.89 and 14.89 mm. The height field is zero. Use the model and a real part for clearance checks.

## How to use this package

1. Lay the body parallel to the board. Check that the body and bends fit between the holes. The lead centers must be 17.78 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_1W` manually. The source file was `RES_1W.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|17.78|
|STEP lead spacing|17.78|
|Hole diameter|1.2|
|Top pad size|2.54 × 2.54|
|Model wire diameter|0.8|
|Bend radius at wire center|0.9|
|Inside and outside radii|0.5 / 1.3|

The radius describes the model. Check the permitted bend for the actual part. The center radius comes from the toroidal surface.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|0.0|0.0|
|2|2|17.78|0.0|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
