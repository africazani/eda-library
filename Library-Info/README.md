[English](README.md) | [فارسی](README.fa.md)

# Your first part in Altium Designer

[Home](../README.md) · [Resistors](../Components/Resistors/) · [Modules](../Components/Modules/)

This exercise places one resistor on a practice board. Start with a new PCB project containing a saved schematic (`.SchDoc`) and a saved board (`.PcbDoc`). In the Projects panel, use **Add New to Project** for each missing document. Save the project. Menu names can vary by version.

## 1. Choose the files

Imagine a horizontal resistor whose formed leads are 10.16 mm apart. Measure from the center of one straight lead to the center of the other where they enter the board. Open the [10.16 mm example](../Components/Resistors/R_Axial_P10.16mm_0.25W/). Check the body length and lead diameter on your own part before using it.

|File|What it controls|What to do|
|---|---|---|
|[Resistor.SchLib](../Components/Resistors/Shared/Schematic/Resistor.SchLib)|The circuit symbol and pin numbers|Place this in the schematic.|
|[10.16 mm PcbLib](../Components/Resistors/R_Axial_P10.16mm_0.25W/Footprint/R_Axial_P10.16mm_0.25W.PcbLib)|Copper pads, holes and physical layout|Assign this footprint to the symbol.|
|[STEP](../Components/Resistors/R_Axial_P10.16mm_0.25W/STEP/R_Axial_P10.16mm_0.25W.step)|The 3D shape|Optional for separate inspection. The footprint already contains the model.|

Open each file on GitHub and click **Download raw file**. Alternatively use **Code → Download ZIP** on the repository home page and extract the archive. Keep the files in a stable folder. A browser page saved as HTML cannot be installed as a library.

## 2. Install and place the symbol

1. Open the schematic. Open **Panels → Components**. In the panel menu choose **File-based Libraries Preferences**.
2. On **Installed**, use **Install** to add the SchLib and PcbLib. Check that the paths point to the extracted files.
3. In Components choose the symbol library, find `Resistor`, and place one copy. Press Esc to finish. Give it a unique designator such as `R1`. Set the value separately, for example `1 kΩ` for this exercise. The wattage label describes the source package.

## 3. Connect the symbol to its footprint

1. In the schematic open **Tools → Footprint Manager** and select R1. Add a footprint and browse to the downloaded PcbLib. The internal footprint name is `RES_1/4W`.
2. Make it current, check the library path and validate the link. Click **Accept Changes (Create ECO)** to apply the assignment. If a change list opens, review it before executing. Save.
3. Check that pin 1 maps to pad 1 and pin 2 to pad 2. For modules, check every signal in the part page. If a footprint is already linked, inspect that link before adding another.

## 4. Check the result on the board

1. From the schematic choose **Design → Update PCB Document**. Read the engineering change order (ECO), the list of proposed board edits. Choose **Validate Changes**. Resolve missing models or unexpected deletions before **Execute Changes**.
2. Place R1 inside the board outline. In the PCB editor press **2** for the flat view. Check for two pad centers 10.16 mm apart and 1.016 mm holes. Press **3** to inspect the horizontal body. Return with **2**.
3. On a real design, review electrical warnings (ERC), run the board design rule check (DRC), and compare a 1:1 print with the physical part. Check print scale with a ruler first. An unconnected practice part can trigger electrical warnings. A successful transfer alone does not establish fit.

## Troubleshooting

|Symptom|Check first|
|---|---|
|No symbol in Components|Select the installed SchLib and clear the search filter.|
|Footprint not found|Check its internal name and the installed PcbLib path. Reinstall if you moved the folder.|
|Wrong resistor spacing|Two vertical footprints share `RES_STAND`. Enable only the intended file and measure the pad centers.|
|No 3D body|Check the current footprint, 3D view and body visibility before importing anything. A second body can overlap the embedded one.|
|Module appears too high or inverted|Check the header variant, seating plane and pin 1. A bare STEP may use a different origin.|

## Using KiCad

These resistor and module folders supply Altium files and STEP models. A STEP file provides geometry only. If a part includes native KiCad files, register its `.kicad_sym` in the symbol library manager and the `.pretty` folder containing `.kicad_mod` in the footprint library manager. In footprint properties select the STEP under **3D Models** and verify position and rotation.

## Official instructions

- [Altium · Components](https://www.altium.com/documentation/altium-designer/schematic/placed-components)
- [Altium · File-based libraries](https://www.altium.com/documentation/altium-designer/schematic/components-file-based-database-libraries)
- [Altium · Schematic to PCB](https://www.altium.com/documentation/altium-designer/sch-pcb)
- [Altium · PCB layout](https://www.altium.com/documentation/altium-designer/tutorial/component-placement-routing-board)

## Crediting this library in your project

The files are licensed under CC BY 4.0, so you need to give credit. You don't have to put it on the PCB itself. Add one line wherever your project is documented (README, credits page, BOM notes, video description):

```
Altium/KiCad libraries and 3D models by africazani – https://github.com/africazani/eda-library (CC BY 4.0)
```

If you modified the files, mention that they were changed.

## Notes

- Dimensions come from the supplied files unless otherwise stated. Always verify against the latest datasheet before manufacturing a board.
- Logos and trademarks printed on the models belong to their respective owners.

## Changelog

See the notes of each version on the [Releases](https://github.com/africazani/eda-library/releases) page, and [CHANGELOG.md](CHANGELOG.md).
