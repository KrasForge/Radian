---
type: reference
title: "Timing budget and oversampling"
description: "How many clocks a sample allows, what each kind of grid needs, and what this means for latency."
tags: ["timing", "performance", "oversampling"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-d9c6b054bca1dfd56dcc6097
    resource: repo://src/rtl/grid_mesh_tdm.vhd
  - id: openwiki-source-5789aa30aa958b9d84bb3dba
    resource: repo://src/rtl/mesh_resonator.vhd
  - id: openwiki-source-eb349cc22669fee00c5c0e0b
    resource: repo://src/tb/latency_tb.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Timing budget and oversampling

At 100 MHz and 48 kHz there are about **2083 clocks per sample**. All `OS` steps of the grid must fit.

| Grid | Clocks per step | Per sample at OS = 4 |
| --- | --- | --- |
| spatial, any size | about 7 | about 28 |
| time-multiplexed 8×8, STIFFNESS 0 | about 66 | about 264 |
| time-multiplexed 8×8, with STIFFNESS | 322 | 1288 |

- **Spatial** (`grid_mesh`): one arithmetic unit per node. Fast, but large.
- **Time-multiplexed** (`grid_mesh_tdm`): one unit visits all nodes in turn. Small, but slower. This is what a playable build
  uses. Both give exactly the same result.

Stiffness needs eight more neighbours. The time-multiplexed grid reads them in four extra clocks per node, so a node takes
five clocks instead of one.

## Before you change a size

```text
clocks ≈ nodes × (1, or 5 with STIFFNESS) × OS + a little
```

| Setting | With STIFFNESS | Fits? |
| --- | --- | --- |
| 8×8, OS 4 | 1288 | yes |
| 8×8, OS 8 | about 2580 | no |
| 16×16, OS 4 | about 5100 | no |
| 16×16, OS 4, never stiff | about 1030 | yes |

The lower three rows are calculated, not measured. Nothing in the hardware prevents a preset with STIFFNESS on a grid that
is too large for it.

Voices work side by side and do not add up. The effects run between the samples and need few clocks.

## Latency

There is no block of samples to wait for. `latency_tb` measures:

- 27 clocks (270 ns) from the start of a sample to the result, for the **spatial** grid. The time-multiplexed grid needs the
  time in the table above, up to about 13 µs, which is still within the same sample.
- 2 samples (about 42 µs) from I2S input to I2S output, measured with `top_resonator`, the simple version without MIDI and
  effects.
