[English](README.md) | [فارسی](README.fa.md)

# Vertical axial resistor · 6.35 mm · 1W

[KiCad 9](../../../KiCad/README.md) · Search by symbol — `R_Axial_Vertical_P6.35mm_1W`

[Symbol](../Shared/Schematic/Resistor.SchLib) · [Footprint](Footprint/R_Axial_Vertical_P6.35mm_1W.PcbLib) · [3D model](STEP/R_Axial_Vertical_P6.35mm_1W.step) · [Compare sizes](../)

The model name specifies an 11 mm long, 4.5 mm diameter body. The 2 W model uses the same spacing with a larger body. The lead axes in STEP lie at X = -6.35036 and 0.0 mm. The height field is zero. Use the model and a real part for clearance checks.

## How to use this package

1. Stand the body upright with one lead returning down beside it. Check enclosure height. The lead centers must be 6.35 mm apart at board level.
2. Install the two libraries using the [setup guide](../../../Library-Info/README.md). Place `Resistor` and assign `RES_STAND_1W` manually. The source file was `RES_STAND_1W.PcbLib`. Enter the resistance separately.
3. Check the pad positions below. In 3D use the embedded model to preserve its rotation and height. The separate STEP is a copy for inspection.

## Dimensions

|Measurement|mm|
|---|---:|
|PCB pitch|6.35|
|STEP lead spacing|6.35036|
|Hole diameter|1.524|
|Top pad size|3.048 × 3.048|
|Model wire diameter|0.8|
|Bend radius at wire center|1.2|
|Inside and outside radii|0.8 / 1.6|

The radius describes the model. Check the permitted bend for the actual part. The center radius is the mean of the inner and outer arcs.

|Symbol pin|Pad|X (mm)|Y (mm)|
|---|---|---:|---:|
|1|1|0.0|0.0|
|2|2|6.35|0.0|

**Assembly** Both leads pass through the board (THT). Hand or machine assembly suitability is unverified. Wattage comes from the source label. No manufacturer order code is confirmed. Pitch has been checked, but 3D placement in Altium still needs testing.
