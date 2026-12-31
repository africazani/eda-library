[English](README.md) | [فارسی](README.fa.md)

# Chip resistor 1206 · RR3216M

[Compare packages](../) · [Altium symbol](../Shared/Schematic/Resistor.SchLib) · [Altium footprint](Footprint/R_1206_3216Metric.PcbLib) · [STEP](STEP/R_1206_3216Metric.step) · [KiCad 9](../../../KiCad/README.md)

Choose this two-terminal surface-mount pattern if your part drawing calls for these copper pads. The package code describes size. Set resistance separately and check the power rating of the exact part you ordered.

**Hand soldering (HandSolder)** — The collection owner identified enlarged pads as intended for hand soldering. We applied that guidance here. Each pad is 1.2 mm long along the component axis, compared with 1.05 mm in the Vishay reflow example. With the patterns centered, each outer pad edge extends 0.4 mm farther, leaving room for the iron tip.

**Check the gap before ordering a PCB.** This pattern has a 2.0 mm inside gap. That is 0.5 mm larger than the 1.5 mm reflow example for CRCW1206 in the [Vishay D/CRCW datasheet, page 9](https://www.vishay.com/docs/20008/dcrcw.pdf#page=9). The comparison illustrates how land patterns vary. This library preserves the original copper.

![Top copper dimensions in millimeters](pads.svg)

|Top view, mm|Measurement|
|---|---:|
|W × H · one pad along X and Y|1.2 × 1.8|
|P · center spacing|3.2|
|G · inner gap, P − W|2.0|
|S · outside span, P + W|4.4|
|STEP vertex extent, X × Y × Z|3.2 × 1.625 × 0.625|

Dimensions are rounded to 0.001 mm. The diagram shows copper only. The STEP measurement describes model vertices. Use the actual part drawing for tolerances.

## Place and check

1. **Altium** — [install both libraries](../../../Library-Info/README.md). Place `Resistor` and assign `RES_1206` from the linked PcbLib. The original filename is `RES_1206.PcbLib`.
2. **KiCad** — search for `R_1206_3216Metric`. Its footprint is `EDA_Library:R_1206_3216Metric`. For example, enter `10k` in Value for a 10 kΩ resistor. Both formats include the 3D model.
3. Looking from above in the default orientation, pin 1 goes to the left pad and pin 2 to the right. Both are rectangular top pads with no drill. If holes appear, check that you selected the SMD footprint.
4. Measure P and G on the board. In KiCad inspect copper (F.Cu), solder mask openings (F.Mask) and paste apertures (F.Paste). Confirm the stencil and placement rotation with the assembler. For hand soldering, check that the iron can reach both pad ends.

**Verification** KiCad 9.0.3 read both pads and rendered the embedded model. The isolated test layout passed DRC. Pick-and-place compatibility has not been validated. No physical assembly trial is recorded.
