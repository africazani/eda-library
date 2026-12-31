[English](README.md) | [فارسی](README.fa.md)

# Modules

[KiCad 9](../../KiCad/README.md)

[First-time setup](../../Library-Info/README.md) · [All five symbols](Shared/Schematic/Modules.SchLib) · [Pin data](catalog.json)

Choose the board by connector layout and pin count. Click its name for orientation, pin numbers and dimensions. Install either the individual symbol or the shared library. Installing both creates duplicate names. Add the PcbLib for each board you use.

|Board|Symbol|Footprint|3D models|
|---|---|---|---|
|[Tiny RTC · DS1307 + AT24C32](DS1307_TinyRTC_Module/)|[SchLib](DS1307_TinyRTC_Module/Schematic/DS1307_TinyRTC_Module.SchLib)|[PcbLib](DS1307_TinyRTC_Module/Footprint/DS1307_TinyRTC_Module.PcbLib)|[STEP](DS1307_TinyRTC_Module/STEP/)|
|[ESP32-DevKitC V4 · ESP32-WROOM-32U](ESP32-WROOM-32U_DevKitC-38P/)|[SchLib](ESP32-WROOM-32U_DevKitC-38P/Schematic/ESP32-WROOM-32U_DevKitC-38P.SchLib)|[PcbLib](ESP32-WROOM-32U_DevKitC-38P/Footprint/ESP32-WROOM-32U_DevKitC-38P.PcbLib)|[STEP](ESP32-WROOM-32U_DevKitC-38P/STEP/)|
|[HW-411 · LM2596S-ADJ](LM2596S_DCDC_Module/)|[SchLib](LM2596S_DCDC_Module/Schematic/LM2596S_DCDC_Module.SchLib)|[PcbLib](LM2596S_DCDC_Module/Footprint/LM2596S_DCDC_Module.PcbLib)|[STEP](LM2596S_DCDC_Module/STEP/)|
|[PCM5102A · I²S stereo DAC](PCM5102A_DAC_Module/)|[SchLib](PCM5102A_DAC_Module/Schematic/PCM5102A_DAC_Module.SchLib)|[PcbLib](PCM5102A_DAC_Module/Footprint/PCM5102A_DAC_Module.PcbLib)|[STEP](PCM5102A_DAC_Module/STEP/)|
|[microSD · SPI · 74LVC125A + AMS1117-3.3](MicroSD_Card_Adapter/)|[SchLib](MicroSD_Card_Adapter/Schematic/MicroSD_Card_Adapter.SchLib)|[PcbLib](MicroSD_Card_Adapter/Footprint/MicroSD_Card_Adapter.PcbLib)|[STEP](MicroSD_Card_Adapter/STEP/)|

The mounted STEP is embedded in the footprint. Use NoHeaders to inspect the bare module. A bare model does not define a new pad layout. Individual symbol records were compared with the shared source. Opening them in Altium still needs testing.
