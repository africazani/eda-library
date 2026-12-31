[English](README.md) | [فارسی](README.fa.md)

# Vertical axial resistor · 2.54 mm · 0.25W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_Vertical_P2.54mm_0.25W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_Vertical_P2.54mm_0.25W.PcbLib) · [3D model](STEP/R_Axial_Vertical_P2.54mm_0.25W.step) · [Compare sizes](../)

This 100 mil version has its origin away from pad 1. The 150 mil version shares its internal name and has larger holes. The lead axes in STEP lie at Y = -2.54 and 0.0 mm. The height field is zero. Use the model and a real part for clearance checks.

## How to use this package

1. Stand the body upright with one lead returning down beside it. Check enclosure height. The lead centers must be 2.54 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_STAND` manually. The source file was `RES_STAND_100mil.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|2.54|
|STEP lead spacing|2.54|
|Hole diameter|0.762|
|Top pad size|1.524 × 1.524|
|Model wire diameter|0.5|
|Bend radius at wire center|0.5|
|Inside and outside radii|0.25 / 0.75|

The radius describes the model. Check the permitted bend for the actual part. The center radius comes from the toroidal surface.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|-1.651|1.27|
|2|2|0.889|1.27|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
