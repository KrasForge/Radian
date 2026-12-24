---
type: guide
title: "Radian quickstart"
description: "What Radian is, how to run its tests, what has and has not been proven, and where to read on."
tags: ["quickstart", "fpga", "synthesizer", "vhdl"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-cc813ff11ad0ce89adb216cd
    resource: repo://.github/workflows/ghdl-ci.yml
  - id: openwiki-source-d878954f2be2793336c7df68
    resource: repo://sim/Makefile
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Radian quickstart

Radian is a synthesizer in an FPGA. It does not play samples. It computes how a struck surface moves: a grid of points
where each point reacts to its four neighbours, many times per audio sample. You play it with MIDI, control voltage or
the front panel. The project was called Courant before, and many files still use that name.

## Run the tests

You only need GHDL:

```sh
sudo apt-get install -y ghdl
make -C sim
```

This builds and runs every testbench in `src/tb` and stops at the first failure. CI runs the same command.
[Testing](testing.md) says what each testbench covers.

## The way of a note

1. MIDI or CV gives a note. A table turns it into a wave speed for this grid ([MIDI](midi.md), [CV](cv.md)).
2. The current preset adds decay, chaos, material and pickup positions ([presets](presets.md), [panel](panel.md)).
3. A free voice takes these values and strikes its own grid ([polyphony](polyphony.md)).
4. The voices are mixed, go through the effects, and leave over I2S ([signal path](synth_top.md)).

## What is proven

**Everything is proven in simulation only.** No sound has come from a real FPGA, and the two custom boards have never been
made. No Vivado result is recorded, so it is open whether the design fits and is fast enough. See
[deviations and open points](deviations.md).

## Where to go

| I want to | Page |
| --- | --- |
| understand the equation and why it stays stable | [Derivation](derivation.md) |
| know why 24 bits are enough | [Fixed point](fixed_point_analysis.md) |
| understand stiff plates, materials and anisotropy | [Materials and stiffness](materials_stiffness.md) |
| understand the mallet | [Exciters](exciters.md) |
| know what CHAOS does | [Chaos](chaos_characterization.md) |
| change the grid size, oversampling or voice count | [Timing budget](timing_budget.md), [resource budget](resource_budget.md) |
| build for an Arty A7 | [Timing closure and Arty bring-up](timing_closure.md) |
| work on the circuit boards | [Boards](board.md) |

Code: `src/rtl` is the design, `src/tb` the testbenches, `model` the reference in Octave and Python, `syn` the synthesis,
`hardware` the boards, `tools/media` the programs that make sounds and pictures.
