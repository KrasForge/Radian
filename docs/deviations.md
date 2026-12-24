---
type: reference
title: "Deviations and open points"
description: "What is proven only in simulation, where the hardware differs from the reference model, and known gaps."
tags: ["status", "limits", "validation"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-4ef210056bbe0404d0c1afed
    resource: repo://src/rtl/synth_top.vhd
  - id: openwiki-source-eb349cc22669fee00c5c0e0b
    resource: repo://src/tb/latency_tb.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Deviations and open points

Add to this page when something differs from the model, or when a measurement on hardware exists.

## Not yet shown on hardware

- [ ] Sound from a real FPGA
- [ ] Latency with a scope, to compare with the [simulated 2 samples](timing_budget.md#latency)
- [ ] Fit and speed in Vivado, at 116 of 120 DSP blocks
- [ ] The custom boards: nothing has been made

## Known gaps in the design

| Gap | Effect |
| --- | --- |
| `synth_top` has no setting for the CV scale | [wrong pitch](cv.md#open-wrong-scale-on-the-custom-board) on the custom board |
| No top level for the custom board | [cannot be built](board.md#missing-before-it-makes-sound) yet |
| Saved presets are only in registers | [lost on reset](presets.md#recall-and-save) |
| One reset for two clocks | should be synchronised for each clock in a real build |
| No check of the clock budget | STIFFNESS on a [larger grid](timing_budget.md#before-you-change-a-size) can take too long |

## Differences from floating point, on purpose

| Subject | Difference |
| --- | --- |
| numbers | 24 bits, saturating; [error -85.6 dBFS](fixed_point_analysis.md) |
| rounding | to the nearest value at every multiplication |
| strike | small, to leave head-room |
| mallet | the square of the compression is approximated with shifts |
| musical strikes | small changes in level and pickup position |

Where a testbench compares with a [golden trace](testing.md#golden-traces), the hardware matches the fixed-point model bit for
bit. The effects have no such reference; their tests check behaviour.

## Sound examples

The clips in the README come from the simulated I2S output of an older version, before effects, mallet and stiffness. They
are not recordings of hardware. The A/B clip for CHAOS comes from the floating-point model.
