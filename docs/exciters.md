---
type: concept
title: "Exciters: mallet and strike shapes"
description: "How a strike reaches the surface: shaped strikes, the physical mallet and its HARDNESS, and what is only a study."
tags: ["physics", "mallet", "excitation"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-52a5045f8712beb027f0d170
    resource: repo://src/rtl/physical_mallet.vhd
  - id: openwiki-source-080a33c409e5c5e6c5c612e8
    resource: repo://src/rtl/physical_pkg.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Exciters: mallet and strike shapes

## CHARACTER

| Code | Strike |
| --- | --- |
| 0 | AUTO: material and velocity decide |
| 1 | point |
| 2 | soft, broad mallet |
| 3 | pluck |
| 4 | rim, hard |
| 5 | scrape |

STRIKE X and Y place the strike, in quarter steps of the grid. STRIKE SIZE selects one of four footprints, from a point to
13 nodes.

## The physical mallet

If HARDNESS is not zero and CHARACTER is AUTO or mallet, the strike is not a fixed pulse. A small mass moves, touches the
surface and is pushed back:

```text
compression = hammer position − surface position
force       ≈ hardness × compression²
velocity    = velocity − force / 128
position    = position + velocity
```

The mallet feels how the surface really moves under it, so the contact can end early or late. When mallet and surface part,
the contact is over; there is no second hit. A time limit ends the contact in any case.

HARDNESS and velocity do different things: velocity is how fast the mallet arrives, HARDNESS how stiff its head is.

| HARDNESS | Contact time |
| --- | --- |
| `0x20` | 0.94 ms |
| `0x80` | 0.69 ms |
| `0xFF` | 0.55 ms |

A faster strike also shortens the contact. A shorter contact should sound brighter; the tests check only the contact time.

The square is approximated with shifts and additions, so the mallet needs no DSP block. HARDNESS 0 gives exactly the older
pulse. All three factory presets use 0.

## Only studied

The bow in `model/Exciter.m` is not in the hardware. The simple model does not yet reach a reliable stick-slip motion.
