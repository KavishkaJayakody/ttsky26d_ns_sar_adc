![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)

# NS SAR ADC (tt_um_silicon_edge_ns_sar_adc)

**Tiny Tapeout analog submission (shuttle `ttsky26d`, SKY130, 2×2 analog tiles)**

An 8-bit differential SAR ADC with a first-order error-feedback noise-shaping loop. It is part of our Final Year
Project on a *Low-Power Noise-Shaping SAR ADC in the SKY130 CMOS process for energy-constrained sensing applications*.

Read the full datasheet: [docs/info.md](docs/info.md)

> ### Submission status: full NS-SAR
>
> Our previous submission, [ttsky26c_ns_sar_adc](https://github.com/KavishkaJayakody/ttsky26c_ns_sar_adc), taped out
> only the 8-bit differential SAR core, to verify the CDAC, comparator and SAR control path in silicon. This
> submission builds the full noise-shaping SAR on that core: it adds the residue amplifier and noise-shaping loop,
> enables Dynamic Element Matching on the CDAC, adds an on-chip bias mirror, and adds scan debug access to the controller.

## Overview

After each conversion, a ×30 switched-capacitor amplifier stores the residue left on the capacitor DAC on a residue
capacitor. That charge is fed back into the next conversion, which pushes quantisation noise to high frequencies
(NTF = 1 − z⁻¹). With a 96 kHz clock the ADC runs at 8 kS/s; decimating the codes by 8 with a sinc² filter gives about
11.5–11.9 effective bits at 1 kS/s in simulation, against about 7.5 bits for the raw 8-bit output.

- Fully differential 8-bit charge-redistribution CDAC, 256 × 34.6 fF MiM unit capacitors per side, bottom-plate
  sampling with dedicated common-mode switching of the top plates
- Coarse rotation DEM on the three MSBs (7 groups of 32 units, mod-7 pointer); `DEM_OFF` (`ui_in[4]`) switches it off
  for comparison
- Dynamic comparator: preamplifier + StrongArm latch + SR latch
- Residue amplifier: telescopic cascode amplifier, ×30 capacitive feedback
- Synthesised SAR / noise-shaping controller (sky130_scl_9T), 12 clock cycles per conversion
- Non-overlapping clock generator derived from the external conversion clock
- On-chip bias mirror from a single 1 µA reference on `IBIAS`
- Debug: a scan chain through all 47 controller flops and a buffered comparator output
- Full custom layout, GDS and LEF prepared for the Tiny Tapeout analog flow

## Changes from the ttsky26c submission

| Feature | ttsky26c (SAR core) | ttsky26d (this design) |
|---|---|---|
| Noise-shaping loop | Not included | First-order error feedback, selectable with `NS_EN` |
| Dynamic Element Matching | Array designed for it, not enabled | Coarse rotation DEM on b7..b5, can be switched off (`DEM_OFF`) |
| Comparator front end | Preamplifier only | Separate preamplifier or shared cascode amplifier (`AMP_SHARE`) |
| Bias | 5 µA into `IBIAS` | 1 µA drawn out of `IBIAS`, mirrored on chip |
| Clock / reset / enable | `ui_in[0]` / `ui_in[1]` / `ui_in[2]` | Tiny Tapeout `clk` / `rst_n` / `ena` |
| Debug access | None | Scan chain (`ui_in[2:3]`, `uio_out[1]`), comparator output (`uio_out[2]`) |

## Design specifications

| Parameter | Value |
|---|---|
| Architecture | Fully differential conventional-switching SAR with first-order error-feedback noise shaping |
| Resolution | 8-bit raw output; about 11.5–11.9 ENOB after sinc² decimation by 8 (simulation) |
| Process | SKY130 (sky130A), 1.8 V |
| Conversion clock | 96 kHz |
| Conversion cycles | 12 clock cycles per conversion |
| Output data rate | 8 kS/s raw, 1 kS/s after decimation by 8 |
| Positive reference (`VREF_P`) | 1.8 V |
| Negative reference (`VREF_N`) | 0 V |
| Common-mode voltage (`VCM`) | 0.9 V |
| Full scale | ±1.8 V differential |
| Bias current (`IBIAS`) | 1 µA drawn out of the pin |
| Die area | 334.88 µm × 225.76 µm (2×2 analog tiles) |

## Pinout

| Pin | Signal | Description |
|-----|--------|-------------|
| `ua[0]` / `ua[1]` | `V_N` / `V_P` | Differential input, centred at 0.9 V |
| `ua[2]` | `VCM` | Common-mode voltage, 0.9 V |
| `ua[3]` / `ua[4]` | `VREF_P` / `VREF_N` | References, 1.8 V / 0 V |
| `ua[5]` | `IBIAS` | Bias reference, 1 µA drawn out of the pin |
| `clk` | CLK | Conversion clock, 96 kHz (8 kS/s) |
| `rst_n` | RSTN | Active-low reset |
| `ena` | EN | Enable |
| `ui_in[0]` | `NS_EN` | 1 = noise shaping on, 0 = plain 8-bit SAR |
| `ui_in[1]` | `AMP_SHARE` | 0 = separate preamplifier, 1 = shared cascode amplifier |
| `ui_in[2]` | `SCAN_EN` | Scan enable (debug), **keep low in normal use** |
| `ui_in[3]` | `SCAN_IN` | Scan data in (debug) |
| `ui_in[4]` | `DEM_OFF` | 1 = DEM off (fixed capacitor map), 0 = DEM on (normal use) |
| `uo_out[7:0]` | `B[7:0]` | Conversion result (B7 = MSB) |
| `uio_out[0]` | `EOC` | End of conversion: read `uo_out` on its falling edge |
| `uio_out[1]` | `SCAN_OUT` | Scan data out (debug) |
| `uio_out[2]` | `COMP_OUT` | Comparator decision, buffered (debug) |

See [docs/info.md](docs/info.md) for the test procedure and the scan chain order.

## Repository layout

| Path | Contents |
|------|----------|
| [`src/project.v`](src/project.v) | Black-box port declaration for the custom-GDS flow |
| [`gds/`](gds/) | Submitted GDS layout |
| [`lef/`](lef/) | Abstract LEF view |
| [`docs/info.md`](docs/info.md) | Project datasheet |
| [`info.yaml`](info.yaml) | Tiny Tapeout project metadata and pinout |

## Project context

This work is a Final Year Project in the Department of Electronic and Telecommunication Engineering, University of
Moratuwa, Sri Lanka, under the course module EN4203. The wider project investigates a reconfigurable low-power NS-SAR
ADC together with an application-level wireless-powered sensing prototype.

## Contributors

**Department of Electronic and Telecommunication Engineering, University of Moratuwa**

- Viduranga J. K. A.
- Jayakody J. A. K.
- Rajinthan R.
- Munavvar M. A. A.

**Supervisors**

- Dr. Chamira U. S. Edussooriya — University of Moratuwa
- Dr. Nilan Udayanga — Cirtec Medical

## About Tiny Tapeout

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your designs
manufactured on a real chip. To learn more and get started, visit [tinytapeout.com](https://tinytapeout.com).

- [Analog project specifications](https://tinytapeout.com/specs/analog/)
- [FAQ](https://tinytapeout.com/faq/)
- [Join the community](https://tinytapeout.com/discord)

## License

Apache-2.0 — see [LICENSE](LICENSE).
