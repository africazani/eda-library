[English](README.md) | [فارسی](README.fa.md)

# EDA Library

[Get the KiCad 9 libraries and installation guide](KiCad/README.md)

[Start here — place your first part in Altium](Library-Info/README.md)

Practice moving a resistor from schematic to board, or choose a module by pin count and orientation. These two categories currently provide Altium libraries, native KiCad 9 libraries and STEP models. Other categories are being populated.

[SMD and axial resistor dimensions](Components/Resistors/) · [Module symbols and mounting options](Components/Modules/)

---

## Categories

| Folder | Contents |
|---|---|
| [`Resistors`](Components/Resistors/) | Resistors |
| [`Capacitors`](Components/Capacitors/) | Capacitors |
| [`Inductors-Relays-Chokes`](Components/Inductors-Relays-Chokes/) | Inductors, relays and chokes |
| [`Diodes-LEDs`](Components/Diodes-LEDs/) | Diodes and LEDs |
| [`Transistors`](Components/Transistors/) | Transistors and MOSFETs |
| [`ICs`](Components/ICs/) | Integrated circuits |
| [`MCUs`](Components/MCUs/) | Microcontrollers |
| [`Modules`](Components/Modules/) | Modules (ESP32-WROOM-32U, ...) |
| [`Connectors`](Components/Connectors/) | Connectors |
| [`Sensors`](Components/Sensors/) | Sensors |
| [`Crystals-Oscillators`](Components/Crystals-Oscillators/) | Crystals and oscillators |
| [`Switches-Buttons`](Components/Switches-Buttons/) | Switches and buttons |
| [`Displays`](Components/Displays/) | Displays |
| [`Protection`](Components/Protection/) | Fuses, TVS, varistors and other protection |
| [`Mechanical`](Components/Mechanical/) | Mechanical parts (holes, standoffs, enclosures) |
| [`Misc`](Components/Misc/) | Everything else |

## Repository layout

```
/
├── Components/     all parts, sorted by category (one folder per part)
├── Library-Info/   how to use the library, notes and changelog
├── LICENSE
├── README.md
└── README.fa.md
```

- Looking for a specific part? Open [`Components`](Components/) and pick its category.
- Want to know how to install and use the library? See [`Library-Info`](Library-Info/).

Each part lives in its own folder inside its category:

```
Components/<Category>/<Part-Name>/
├── Schematic/ (.SchLib)
├── Footprint/ (.PcbLib)
├── STEP/      (.step – works in any CAD/EDA tool)
└── preview.png
```

## Download

For the latest files, choose **Code → Download ZIP** on the repository home page and extract the archive. For a single part, open its guide, follow a file link and click **Download raw file**. For resistors, also download the shared symbol.

Each part includes only the applicable folders. [Installation and troubleshooting](Library-Info/README.md)

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
You are free to use, modify, and distribute these files, including commercially, as long as you give credit:

> Altium/KiCad libraries and 3D models by **africazani** – https://github.com/africazani/eda-library

How to credit the library in your own project: see [Library-Info](Library-Info/README.md#crediting-this-library-in-your-project).

## Contact

Found a mistake or want a new part? Open an issue or message me on Telegram: **@africazani**
