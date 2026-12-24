---
type: architecture
title: "Polyphony"
description: "How notes get a voice, what happens when all are busy, and what a voice keeps from the moment it is struck."
tags: ["polyphony", "voices"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-f7782ceacfb46c9058e54a43
    resource: repo://src/rtl/poly_voices.vhd
  - id: openwiki-source-207bc617714b90fad2220fc9
    resource: repo://src/rtl/voice_allocator.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Polyphony

Each voice is a complete grid of its own. `NVOICES` sets the number when the design is built; the default is 4.

## Who gets the note

1. A voice that already plays this note.
2. Otherwise the free voice with the lowest number.
3. Otherwise a pointer that goes round takes the next voice.

The pointer is not a list of ages. After some releases, the voice it takes need not be the oldest.

**A released note keeps ringing.** Note-off only marks the voice as free. A new note can then cut its tail.

## What a voice keeps

At the strike, a voice stores pitch, decay, chaos, material, stiffness, hardness, rim, strike and pickup positions. Later
changes on the panel affect only new notes. The effects are shared and change at once.

A strike resets the grid of its voice. To avoid a click, the old output fades into the new one in 32 samples.

The instrument also varies each strike a little: the level by about ±3 %, and each pickup by up to one node. The variation
comes from a fixed sequence, so the same notes after a reset give the same sound.

## Mixing

The output is the average of all voices, also of silent ones. More voices never clip the mix, but a single note is quieter
in a build with more voices.

Voices compute side by side. More voices cost [area](resource_budget.md), not time.
