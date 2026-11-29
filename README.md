![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)

# NS SAR ADC (tt_um_silicon_edge_ns_sar_adc)

An 8-bit differential SAR ADC with a first-order error-feedback noise-shaping loop, for the Tiny Tapeout sky130 shuttle
(analog, 2x2 tiles). Research project by Silicon Edge.

- [Datasheet: how it works, how to test, pinout](docs/info.md)

## Overview

After each conversion, a x30 switched-capacitor amplifier stores the residue left on the capacitor DAC on a residue
capacitor. That charge is fed back into the next conversion, which pushes quantisation noise to high frequencies
(NTF = 1 - z^-1). With a 96 kHz clock the ADC runs at 8 kS/s; decimating the codes by 8 with a sinc² filter gives about
11.5-11.9 effective bits at 1 kS/s in simulation, against about 7.5 bits for the raw 8-bit output.

- Differential charge-redistribution CDAC, 256 x 34.6 fF MiM unit capacitors per side
- Coarse rotation DEM on the three MSBs (7 groups of 32 units, mod-7 pointer)
- Comparator: preamplifier + StrongArm latch + SR latch
- Residue amplifier: telescopic cascode amplifier, x30 capacitive feedback
- Synthesised SAR / noise-shaping controller (sky130_scl_9T), 12 clock cycles per conversion
- On-chip bias mirror from a single 1 µA reference on `IBIAS`
- Debug: a scan chain through all 47 controller flops and a buffered comparator output

## Pinout

| Pin | Signal | Description |
|-----|--------|-------------|
| `ua[0]` / `ua[1]` | `V_N` / `V_P` | Differential input, centred at 0.9 V |
| `ua[2]` | `VCM` | Common-mode voltage, 0.9 V |
| `ua[3]` / `ua[4]` | `VREF_P` / `VREF_N` | References, 1.8 V / 0 V |
| `ua[5]` | `IBIAS` | Bias reference, 1 µA drawn out of the pin |
| `clk` | CLK | Conversion clock, 96 kHz (8 kS/s) |
| `ui_in[0]` | `NS_EN` | 1 = noise shaping on, 0 = plain 8-bit SAR |
| `ui_in[1]` | `AMP_SHARE` | 0 = separate preamplifier, 1 = shared cascode amplifier |
| `ui_in[2]` | `SCAN_EN` | Scan enable (debug), **keep low in normal use** |
| `ui_in[3]` | `SCAN_IN` | Scan data in (debug) |
| `uo_out[7:0]` | `B[7:0]` | Conversion result (B7 = MSB) |
| `uio_out[0]` | `EOC` | End of conversion: read `uo_out` on its falling edge |
| `uio_out[1]` | `SCAN_OUT` | Scan data out (debug) |
| `uio_out[2]` | `COMP_OUT` | Comparator decision, buffered (debug) |

## Repository contents

| Path | Contents |
|------|----------|
| [`gds/`](gds/) | Layout (GDS) |
| [`lef/`](lef/) | Abstract view (LEF) |
| [`src/project.v`](src/project.v) | Blackbox Verilog stub of the top module |
| [`docs/info.md`](docs/info.md) | Datasheet |
| [`info.yaml`](info.yaml) | Tiny Tapeout project metadata and pinout |

## About Tiny Tapeout

Tiny Tapeout is an educational project that makes it easier and cheaper to get designs manufactured on a real chip. See
https://tinytapeout.com and the [analog specs page](https://tinytapeout.com/specs/analog/).
