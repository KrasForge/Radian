---
type: guide
title: "Timing closure and Arty bring-up"
description: "Building for the Arty A7: constraints, the build that fails on bad timing, clocks for the converter, and first checks."
tags: ["vivado", "arty", "timing", "bring-up"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-fbf8e695eeddd4008601352b
    resource: repo://src/rtl/i2s_clkgen.vhd
  - id: openwiki-source-a7fabc354390fd15907bc046
    resource: repo://syn/vivado/arty_synth.vhd
  - id: openwiki-source-4d33435035be94bd4c505393
    resource: repo://syn/vivado/arty_synth.xdc
  - id: openwiki-source-5a333bed84da9e374c53e276
    resource: repo://syn/vivado/build_synth.tcl
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Timing closure and Arty bring-up

**This has not been done yet.** The files are ready; no result of a run is recorded.

## Build

```sh
# playable instrument: part, voices, NX, NY, OS, time-multiplexed
vivado -mode batch -source syn/vivado/build_synth.tcl -tclargs xc7a100tcsg324-1 4 8 8 4 true
# only the resonator
vivado -mode batch -source syn/vivado/build_arty.tcl -tclargs xc7a35ticsg324-1L 2 2 4
```

Both scripts place and route, and end with an error if the slack is negative. For the instrument use the A7-100T; with
effects, four voices need [more DSP blocks](resource_budget.md) than the A7-35T has.

## Constraints

- `sys_clk` and the audio clock are declared as **unrelated**, so Vivado does not check paths between them.
- `set_bus_skew` still limits how far the bits of one crossing word may be apart. The [handshake](synth_top.md#two-clocks)
  needs this.
- Reset, buttons, switches, MIDI and gate are not timed.

If you add a crossing between the clocks, use `cdc_word` and add its skew limit. The constraint finds the register by its
name, so renaming an instance switches the check off, and Vivado only gives a warning.

Inside a node, each multiplication has registers before and after it. This is what makes 100 MHz plausible.

## Clocks for the converter

The converters on the Pmod I2S2 (CS5343, CS4344) have no registers. They start when the clocks are right:

| Clock | Rate |
| --- | --- |
| MCLK | 256 × sample rate |
| BCLK | 64 × sample rate |
| LRCK | sample rate |

The wrapper makes MCLK as 1000 MHz / 81.375 = 12.2888 MHz. That is 65 ppm above 12.288 MHz, about 0.1 cent, and not audible.
The custom board has its own 12.288 MHz oscillator.

## First sound

1. With a scope, check MCLK, BCLK and LRCK, and the ratio 256 : 64 : 1.
2. Play a note and check that data appears on SDIN.
3. Listen at a low level first.
4. Record the output at 48 kHz and compare it with the model: `octave-cli --eval "compare_capture('strike.wav')"` in `model/`.
5. Write the result into [deviations](deviations.md).
