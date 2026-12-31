[English](README.md) | [فارسی](README.fa.md)

# Resistors

[KiCad 9](../../KiCad/README.md)

[First-time setup](../../Library-Info/README.md) · [Symbol and assignment](Shared/) · [Download SchLib](Shared/Schematic/Resistor.SchLib) · [Catalog](catalog.json)

## Surface-mount chip resistors

**Hand soldering (HandSolder)** — These four patterns were classified using the owner’s guidance and the pad length for each size compared with the Vishay reflow example. The gap alone cannot identify the intended process.

Click the size for a dimensioned copper drawing, reflow comparison and installation steps. All dimensions are in mm. Through-hole parts are listed below.

|Size|Metric code|One pad|Pitch|Inner gap|Outer span|
|---|---|---:|---:|---:|---:|
|[0805](R_0805_2012Metric/README.md)|RR2012M|1.0 × 1.5|2.2|1.2|3.2|
|[1206](R_1206_3216Metric/README.md)|RR3216M|1.2 × 1.8|3.2|2.0|4.4|
|[2010](R_2010_5025Metric/README.md)|RR5025M|1.8 × 2.7|4.826|3.026|6.626|
|[2512](R_2512_6332Metric/README.md)|RR6332M|2.5 × 3.4|6.096|3.596|8.596|

## Axial through-hole resistors

## Which package fits?

1. Choose horizontal if the body lies along the board. Choose vertical if the body stands upright and one lead bends back down. Check enclosure height.
2. Measure the lead centers where they enter the board. This distance is pitch. The bend radius is measured to the center of the curved wire. All sizes below are in millimeters.
3. Check wire and hole diameters against your actual part and fabrication tolerances. Click a wattage label for the drawing data and installation notes. The label comes from the source library. No manufacturer order code is confirmed.

## Horizontal

|Source label and guide|Pitch|Bend radius|Wire Ø|Hole Ø|Pad width|Files|
|---|---:|---:|---:|---:|---:|---|
|[0.25W](R_Axial_P10.16mm_0.25W/)|10.16|0.5|0.6|1.016|2.032|[PCB](R_Axial_P10.16mm_0.25W/Footprint/R_Axial_P10.16mm_0.25W.PcbLib) · [STEP](R_Axial_P10.16mm_0.25W/STEP/R_Axial_P10.16mm_0.25W.step)|
|[0.5W](R_Axial_P12.70mm_0.5W/)|12.7|1|0.75|1.2|2.54|[PCB](R_Axial_P12.70mm_0.5W/Footprint/R_Axial_P12.70mm_0.5W.PcbLib) · [STEP](R_Axial_P12.70mm_0.5W/STEP/R_Axial_P12.70mm_0.5W.step)|
|[1W](R_Axial_P17.78mm_1W/)|17.78|0.9|0.8|1.2|2.54|[PCB](R_Axial_P17.78mm_1W/Footprint/R_Axial_P17.78mm_1W.PcbLib) · [STEP](R_Axial_P17.78mm_1W/STEP/R_Axial_P17.78mm_1W.step)|
|[5W](R_Axial_P27.94mm_5W/)|27.94|1.5|0.75|1.016|2.54|[PCB](R_Axial_P27.94mm_5W/Footprint/R_Axial_P27.94mm_5W.PcbLib) · [STEP](R_Axial_P27.94mm_5W/STEP/R_Axial_P27.94mm_5W.step)|

The 1 W model name includes 1.2w. The pitch matches. Confirm the body dimensions and power rating independently.

## Vertical

|Source label and guide|Pitch|Bend radius|Wire Ø|Hole Ø|Pad width|Files|
|---|---:|---:|---:|---:|---:|---|
|[0.25W](R_Axial_Vertical_P2.54mm_0.25W/)|2.54|0.5|0.5|0.762|1.524|[PCB](R_Axial_Vertical_P2.54mm_0.25W/Footprint/R_Axial_Vertical_P2.54mm_0.25W.PcbLib) · [STEP](R_Axial_Vertical_P2.54mm_0.25W/STEP/R_Axial_Vertical_P2.54mm_0.25W.step)|
|[0.25W](R_Axial_Vertical_P3.81mm_0.25W/)|3.81|0.9|0.6|1.016|2.032|[PCB](R_Axial_Vertical_P3.81mm_0.25W/Footprint/R_Axial_Vertical_P3.81mm_0.25W.PcbLib) · [STEP](R_Axial_Vertical_P3.81mm_0.25W/STEP/R_Axial_Vertical_P3.81mm_0.25W.step)|
|[1W](R_Axial_Vertical_P6.35mm_1W/)|6.35|1.2|0.8|1.524|3.048|[PCB](R_Axial_Vertical_P6.35mm_1W/Footprint/R_Axial_Vertical_P6.35mm_1W.PcbLib) · [STEP](R_Axial_Vertical_P6.35mm_1W/STEP/R_Axial_Vertical_P6.35mm_1W.step)|
|[2W](R_Axial_Vertical_P6.35mm_2W/)|6.35|1.2|0.8|1.524|3.048|[PCB](R_Axial_Vertical_P6.35mm_2W/Footprint/R_Axial_Vertical_P6.35mm_2W.PcbLib) · [STEP](R_Axial_Vertical_P6.35mm_2W/STEP/R_Axial_Vertical_P6.35mm_2W.step)|

Both quarter-watt files use `RES_STAND`. Enable only the file for your pitch. The 1 W and 2 W parts share 6.35 mm spacing, but the model names specify 11 and 15 mm body lengths respectively. Hand or automatic placement suitability is unverified for all rows.
