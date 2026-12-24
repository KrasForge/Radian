---
type: reference
title: "Resource budget"
description: "How many DSP blocks each part needs, which FPGA fits what, and how reliable these numbers are."
tags: ["resources", "dsp", "synthesis", "fpga"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-d9c6b054bca1dfd56dcc6097
    resource: repo://src/rtl/grid_mesh_tdm.vhd
  - id: openwiki-source-4ef210056bbe0404d0c1afed
    resource: repo://src/rtl/synth_top.vhd
  - id: openwiki-source-41a2fab9bded932597ab1447
    resource: repo://syn/README.md
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Resource budget

**All numbers are estimates from the open-source tools Yosys and GHDL.** No Vivado result is recorded. The count of logic
cells for the time-multiplexed grid is known to be too high, because Yosys builds its memories from logic.

DSP blocks (hardware multipliers) are the scarce part.

| Part | DSP |
| --- | --- |
| one arithmetic unit | 18 |
| one time-multiplexed voice, any grid size | 18 |
| physical mallet | 0 |
| all effects | 23 |
| panel controller | 1 |
| **four voices with effects (`synth_top`)** | **116** |

The FPGA of the custom board, an XC7A50T, has 120. With the panel controller, 117 are used. Any new multiplication must be
planned; shifts and additions are free of DSP blocks.

## Spatial grids

One unit per node, so 18 DSP per node:

| Grid | DSP | A7-35T (90) | A7-100T (240) |
| --- | --- | --- | --- |
| 2×2 | 72 | fits | fits |
| 3×3 | 162 | no | fits |
| 8×8 | 1152 | no | no |

So a playable grid must be time-multiplexed: set `TIME_MUX = true`. In `synth_top` the default is `false`.

## Voices without effects (older measurement)

About 6 + 18 per voice: 24 DSP for one voice, 74 for four, 146 for eight. The effects came later, so four voices with effects
no longer fit an A7-35T.

## Measure again

```sh
cd syn/yosys && ./report_util.sh
```

Use Vivado for a decision: `syn/vivado/build_synth.tcl` writes a report and
[fails](timing_closure.md) if the timing is not met.
