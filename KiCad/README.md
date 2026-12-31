[English](README.md) | [فارسی](README.fa.md)

# EDA Library for KiCad 9

[Symbol library](EDA_Library.kicad_sym) · [Footprint library](EDA_Library.pretty/) · [Repository](https://github.com/africazani/eda-library)

Each symbol already points to one footprint. Each footprint contains its mounted STEP model. All 18 variants are editable. Keep the two libraries together in a stable folder.

## First installation

1. Download the [repository ZIP](https://github.com/africazani/eda-library/archive/refs/heads/main.zip) and extract it. Open the KiCad folder. If you have the smaller KiCad package, extract that instead.
2. Open a KiCad 9 project. In **Schematic Editor → Preferences → Manage Symbol Libraries**, choose **Project Specific** for this project or **Global** for every project. Use the folder button to add **EDA_Library.kicad_sym**. Click OK.
3. In **PCB Editor → Preferences → Manage Footprint Libraries** choose the same scope. Add the entire **EDA_Library.pretty** directory. Set its nickname to exactly `EDA_Library` so the links resolve. Click OK.
4. In the schematic press **A**, search for `R_Axial_P10.16mm_0.25W` and place it. Press **E** over it. Set Value to the resistance you need, for example `1k`. Check Footprint reads `EDA_Library:R_Axial_P10.16mm_0.25W`.
5. Annotate the schematic to give each part a unique reference. Save and use **Tools → Update PCB from Schematic** (F8). Review the changes, update and place the part. Check for 10.16 mm between pad centers. In PCB Editor press **Alt+3** to open 3D Viewer.

## Select a variant

The two Tiny RTC symbols have different pin positions. Choose BatteryUp for access to the cell from above, or ComponentsUp for the component side up. For upright resistors, check pitch and enclosure height. P in a resistor name denotes hole pitch in mm. The power label is from the source library. Enter resistance separately.

|Search for this symbol|Assigned footprint|Part guide|
|---|---|---|
|`TinyRTC_DS1307_ComponentsUp`|[TinyRTC_DS1307_ComponentsUp](EDA_Library.pretty/TinyRTC_DS1307_ComponentsUp.kicad_mod)|[Details](../Components/Modules/DS1307_TinyRTC_Module/README.md)|
|`TinyRTC_DS1307_BatteryUp`|[TinyRTC_DS1307_BatteryUp](EDA_Library.pretty/TinyRTC_DS1307_BatteryUp.kicad_mod)|[Details](../Components/Modules/DS1307_TinyRTC_Module/README.md)|
|`ESP32-DevKitC-38P`|[ESP32-DevKitC-38P_Header](EDA_Library.pretty/ESP32-DevKitC-38P_Header.kicad_mod)|[Details](../Components/Modules/ESP32-WROOM-32U_DevKitC-38P/README.md)|
|`LM2596S_DCDC_Module`|[LM2596S_HW411_Module](EDA_Library.pretty/LM2596S_HW411_Module.kicad_mod)|[Details](../Components/Modules/LM2596S_DCDC_Module/README.md)|
|`MicroSD_Card_Adapter`|[MicroSD_Adapter_6P_Header](EDA_Library.pretty/MicroSD_Adapter_6P_Header.kicad_mod)|[Details](../Components/Modules/MicroSD_Card_Adapter/README.md)|
|`PCM5102A_DAC_Module`|[PCM5102A_DAC_Module_Header](EDA_Library.pretty/PCM5102A_DAC_Module_Header.kicad_mod)|[Details](../Components/Modules/PCM5102A_DAC_Module/README.md)|
|`R_Axial_P10.16mm_0.25W`|[R_Axial_P10.16mm_0.25W](EDA_Library.pretty/R_Axial_P10.16mm_0.25W.kicad_mod)|[Details](../Components/Resistors/R_Axial_P10.16mm_0.25W/README.md)|
|`R_Axial_P12.70mm_0.5W`|[R_Axial_P12.70mm_0.5W](EDA_Library.pretty/R_Axial_P12.70mm_0.5W.kicad_mod)|[Details](../Components/Resistors/R_Axial_P12.70mm_0.5W/README.md)|
|`R_Axial_P17.78mm_1W`|[R_Axial_P17.78mm_1W](EDA_Library.pretty/R_Axial_P17.78mm_1W.kicad_mod)|[Details](../Components/Resistors/R_Axial_P17.78mm_1W/README.md)|
|`R_Axial_P27.94mm_5W`|[R_Axial_P27.94mm_5W](EDA_Library.pretty/R_Axial_P27.94mm_5W.kicad_mod)|[Details](../Components/Resistors/R_Axial_P27.94mm_5W/README.md)|
|`R_Axial_Vertical_P2.54mm_0.25W`|[R_Axial_Vertical_P2.54mm_0.25W](EDA_Library.pretty/R_Axial_Vertical_P2.54mm_0.25W.kicad_mod)|[Details](../Components/Resistors/R_Axial_Vertical_P2.54mm_0.25W/README.md)|
|`R_Axial_Vertical_P3.81mm_0.25W`|[R_Axial_Vertical_P3.81mm_0.25W](EDA_Library.pretty/R_Axial_Vertical_P3.81mm_0.25W.kicad_mod)|[Details](../Components/Resistors/R_Axial_Vertical_P3.81mm_0.25W/README.md)|
|`R_Axial_Vertical_P6.35mm_1W`|[R_Axial_Vertical_P6.35mm_1W](EDA_Library.pretty/R_Axial_Vertical_P6.35mm_1W.kicad_mod)|[Details](../Components/Resistors/R_Axial_Vertical_P6.35mm_1W/README.md)|
|`R_Axial_Vertical_P6.35mm_2W`|[R_Axial_Vertical_P6.35mm_2W](EDA_Library.pretty/R_Axial_Vertical_P6.35mm_2W.kicad_mod)|[Details](../Components/Resistors/R_Axial_Vertical_P6.35mm_2W/README.md)|
|`R_0805_2012Metric`|[R_0805_2012Metric](EDA_Library.pretty/R_0805_2012Metric.kicad_mod)|[Details](../Components/Resistors/R_0805_2012Metric/README.md)|
|`R_1206_3216Metric`|[R_1206_3216Metric](EDA_Library.pretty/R_1206_3216Metric.kicad_mod)|[Details](../Components/Resistors/R_1206_3216Metric/README.md)|
|`R_2010_5025Metric`|[R_2010_5025Metric](EDA_Library.pretty/R_2010_5025Metric.kicad_mod)|[Details](../Components/Resistors/R_2010_5025Metric/README.md)|
|`R_2512_6332Metric`|[R_2512_6332Metric](EDA_Library.pretty/R_2512_6332Metric.kicad_mod)|[Details](../Components/Resistors/R_2512_6332Metric/README.md)|

## Troubleshooting and verification

- If the footprint is missing, verify the nickname and the path to the extracted .pretty folder. If the symbol is missing, check the selected library scope.
- For a missing 3D body, check model visibility and use the original KiCad 9 footprint. Adding another STEP may duplicate the body. Bare module models remain in the original STEP folders.
- The part guides use Altium coordinates. KiCad reverses the Y sign. Compare pad numbers and distances. For microSD check MISO pin 4 against your board. The 1 W horizontal resistor source model mentions 1.2w. Verify the actual body before ordering.
- Tested with KiCad 9.0.3. All 111 pads, 18 symbol links and embedded STEP copies were checked. Unwired test layouts passed DRC and rendered in 3D. Check electrical types, mechanical clearance, ERC and DRC on your own design. Physical fit and assembly method are unverified.

[KiCad schematic manual](https://docs.kicad.org/9.0/en/eeschema/eeschema.html) · [PCB manual](https://docs.kicad.org/9.0/en/pcbnew/pcbnew.html)

Adapted from the Altium libraries in [africazani/eda-library](https://github.com/africazani/eda-library). Changes include KiCad symbols, variant links and fabrication layers. [CC BY 4.0](../LICENSE). Retain applicable credits and note your modifications.
