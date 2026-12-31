[English](README.md) | [فارسی](README.fa.md)

# Horizontal axial resistor · 12.7 mm · 0.5W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_P12.70mm_0.5W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_P12.70mm_0.5W.PcbLib) · [3D model](STEP/R_Axial_P12.70mm_0.5W.step) · [Compare sizes](../)

The original STEP name includes 4.7M. Set the resistance in the schematic. Bend centers at X = ±5.35 mm give 2 × (5.35 + 1) = 12.7 mm. The height field is zero. Use the model and a real part for clearance checks.

## How to use this package

1. Lay the body parallel to the board. Check that the body and bends fit between the holes. The lead centers must be 12.7 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_1/2W` manually. The source file was `RES_0.5W.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|12.7|
|STEP lead spacing|12.7|
|Hole diameter|1.2|
|Top pad size|2.54 × 2.54|
|Model wire diameter|0.75|
|Bend radius at wire center|1|
|Inside and outside radii|0.625 / 1.375|

The radius describes the model. Check the permitted bend for the actual part. The center radius comes from the toroidal surface.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|0|0|
|2|2|12.7|0|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
