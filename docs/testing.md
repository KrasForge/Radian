---
type: guide
title: "Testing and reference models"
description: "Which testbench covers what, how golden traces are made, and how to render sound from the design."
tags: ["testing", "simulation", "ghdl", "octave"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-d878954f2be2793336c7df68
    resource: repo://sim/Makefile
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Testing and reference models

```sh
make -C sim            # all testbenches
make -C sim WAVE=1     # also write waveforms (very large)
make -C sim clean
```

Every testbench checks itself and stops with an error. Add a file `src/tb/<name>_tb.vhd` and it runs with the others.

| Area | Testbenches |
| --- | --- |
| arithmetic, node | `fdtd_pkg_tb`, `node_element_tb` |
| grid | `grid_mesh_tb`, `mesh_impulse_tb`, `nl_mesh_tb`, `boundary_tb`, `pickup_tb`, `runtime_mesh_tb` |
| time-multiplexed = spatial | `tdm_tb` |
| stiffness, mallet | `stiffness_tb`, `mallet_tb` |
| oversampling, latency | `mesh_resonator_tb`, `latency_tb`, `top_resonator_tb` |
| clocks and I2S | `cdc_word_tb`, `sample_strobe_tb`, `i2s_clkgen_tb`, `i2s_transceiver_tb` |
| playing | `midi_frontend_tb`, `cv_frontend_tb`, `pitch_calibration_tb`, `poly_tb` |
| controls | `control_bus_tb`, `preset_bank_tb`, `preset_top_tb`, `panel_ctrl_tb`, `adc_mcp3208_tb`, `musical_controls_tb`, `musical_refine_tb` |
| effects, whole instrument | `fx_chain_tb`, `synth_top_tb` |

## Golden traces

The files `src/tb/*_trace.txt` contain the exact expected numbers. They come from models written separately in Octave or
Python, in `model/`. The testbenches compare every step.

If you change the arithmetic on purpose, change the model **first**, write the trace again, and then change the VHDL. Do not
copy the output of the VHDL into a trace: then the test proves nothing.

`*_trace.txt` in `src/tb` is ignored by Git. A new trace must be added with `git add -f`.

## Listen to the design

`tools/media/scripts/rtl/build_renderer.sh` turns the VHDL into a program with Verilator, which plays the notes in
`tools/media/scores/` and writes the I2S output to a file. The pieces take hours. `tools/media/README.md` describes this and
the programs for pictures and 3D models. Their output is ignored by Git.
