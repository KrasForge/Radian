---
type: concept
title: "What CHAOS does"
description: "The non-linear term in practice: brightness, the route into chaos, aliasing, and how the control is scaled."
tags: ["physics", "chaos", "aliasing"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-5789aa30aa958b9d84bb3dba
    resource: repo://src/rtl/mesh_resonator.vhd
  - id: openwiki-source-4ef210056bbe0404d0c1afed
    resource: repo://src/rtl/synth_top.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# What CHAOS does

CHAOS sets $\alpha$ in $\gamma^2 + \alpha u^2$: a strongly bent spot becomes stiffer. This creates new overtones. Loudness
matters as much as the control, because of the square.

## From bright to chaotic

`model/chaos_study.m` drives one node and raises $\alpha$ (drive 0.7):

| $\alpha$ | Behaviour |
| --- | --- |
| below 0.2 | almost linear, clean |
| 0.2 to 0.5 | brighter |
| 0.55 to 0.9 | period doubling and chaos |
| above 0.9 | regular again, because the clamp removes the effect |

In the whole range the output stayed bounded. The reason is the [clamp](derivation.md#why-the-clamp-is-at-0451) together
with saturating arithmetic.

These are raw values of the study. In the instrument, `synth_top` adds the preset and the mod CV, limits the sum to 0.4 and
scales it with the pitch, so that the effect stays useful for low and high notes. MIDI velocity does not change CHAOS.

## Aliasing

Squaring makes frequencies above half the sample rate, and these fold back as wrong tones. So the grid runs `OS` times per
sample and the results are averaged. Compared with 16× (9×9 nodes, hard strike):

| OS | Signal to error |
| --- | --- |
| 1 | -8.7 dB |
| 2 | -5.0 dB |
| 4 | +0.3 dB |
| 8 | +10.0 dB |

Oversampling reduces aliasing and does not remove it. The default is 4. For very hard or chaotic sounds 8 is better, if the
[clock budget](timing_budget.md) allows it. The average is a simple filter; a better one is possible later.
