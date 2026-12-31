[English](README.md) | [فارسی](README.fa.md)

# Chip resistor 2010 · RR5025M

[Compare packages](../) · [Altium symbol](../Shared/Schematic/Resistor.SchLib) · [Altium footprint](Footprint/R_2010_5025Metric.PcbLib) · [STEP](STEP/R_2010_5025Metric.step) · [KiCad 9](../../../KiCad/README.md)

Choose this two-terminal surface-mount pattern if your part drawing calls for these copper pads. The package code describes size. Set resistance separately and check the power rating of the exact part you ordered.

**Hand soldering (HandSolder)** — The collection owner identified enlarged pads as intended for hand soldering. We applied that guidance here. Each pad is 1.8 mm long along the component axis, compared with 1.45 mm in the Vishay reflow example. With the patterns centered, each outer pad edge extends 0.113 mm farther, leaving room for the iron tip.

**Check the gap before ordering a PCB.** This pattern has a 3.026 mm inside gap. That is 0.474 mm smaller than the 3.5 mm reflow example for CRCW2010 in the [Vishay D/CRCW datasheet, page 9](https://www.vishay.com/docs/20008/dcrcw.pdf#page=9). The comparison illustrates how land patterns vary. This library preserves the original copper.

![Top copper dimensions in millimeters](pads.svg)

|Top view, mm|Measurement|
|---|---:|
|W × H · one pad along X and Y|1.8 × 2.7|
|P · center spacing|4.826|
|G · inner gap, P − W|3.026|
|S · outside span, P + W|6.626|
|STEP vertex extent, X × Y × Z|5.0 × 2.525 × 0.625|

Dimensions are rounded to 0.001 mm. The diagram shows copper only. The STEP measurement describes model vertices. Use the actual part drawing for tolerances.

## Place and check

1. **Altium** — [install both libraries](../../../Library-Info/README.md). Place `Resistor` and assign `RES_2010` from the linked PcbLib. The original filename is `RES_2010.PcbLib`.
2. **KiCad** — search for `R_2010_5025Metric`. Its footprint is `EDA_Library:R_2010_5025Metric`. For example, enter `10k` in Value for a 10 kΩ resistor. Both formats include the 3D model.
3. Looking from above in the default orientation, pin 1 goes to the left pad and pin 2 to the right. Both are rectangular top pads with no drill. If holes appear, check that you selected the SMD footprint.
4. Measure P and G on the board. In KiCad inspect copper (F.Cu), solder mask openings (F.Mask) and paste apertures (F.Paste). Confirm the stencil and placement rotation with the assembler. For hand soldering, check that the iron can reach both pad ends.

**Verification** KiCad 9.0.3 read both pads and rendered the embedded model. The isolated test layout passed DRC. Pick-and-place compatibility has not been validated. No physical assembly trial is recorded.
