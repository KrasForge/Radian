---
type: concept
title: "Fixed-point arithmetic (Q1.23)"
description: "The number format, what was measured against floating point, and the rules that keep the sound clean."
tags: ["fixed-point", "numerics", "dsp"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-21c15669e135711329baddfc
    resource: repo://src/rtl/fdtd_pkg.vhd
  - id: openwiki-source-b13500c8e8bf6ba64ed0c932
    resource: repo://src/rtl/midi_frontend.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Fixed-point arithmetic (Q1.23)

Every value is a signed 24-bit number between -1 and just under +1, with 23 bits after the point. All arithmetic is in
`src/rtl/fdtd_pkg.vhd`.

## 1. Measured error

`model/quantization_study.m` compares floating point (`Mesh2D.m`) with the exact fixed-point model (`QMesh2D.m`). Conditions:
32×32 nodes, fixed edge, 48 kHz, 0.8 s, strike 0.15.

| Measure | Result |
| --- | --- |
| signal to noise | 66.6 dB |
| noise floor | -85.6 dBFS |
| clipped values | 0 of 39.3 million |
| change in decay time | +0.05 % |

## 2. Coefficients need all their bits

`a0` and `sigk1` are just below 1. For a long decay the difference from 1 is about $2^{-15}$. With 12 fractional bits
`sigk1` rounds to exactly 1, the damping disappears and the surface rings for minutes. With 14 bits the decay time is wrong
by half. Keep at least 20 bits; the design uses all 23.

This matters more than the width of the stored state.

## 3. Rounding

Every multiplication rounds to the nearest value. Cutting off the low bits would be cheaper, but always rounds down. The
grid feeds its result back into itself, so this small error adds up to an offset about 1000 times as large, and costs 3 dB.

## 4. Accumulator

Sums use 48 bits at the same scale, which leaves 25 bits above the point; the worst case needs about 4. The result is
limited to 24 bits only when it is stored. So an overflow clips softly and never wraps around.

## 5. Head-room

In the study, a strike of size 1 moved the surface to about 5.4, far out of range. So the strike must be small. The playable
path uses a maximum of 0.002 and raises the level [after the grid](synth_top.md#after-the-voices).
