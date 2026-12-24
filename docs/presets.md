---
type: reference
title: "Presets and registers"
description: "The 16 registers, the factory presets, and saving, which does not survive a reset."
tags: ["presets", "registers", "reference"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-a2aba04378703a96032ed10c
    resource: repo://src/rtl/preset_bank.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Presets and registers

A preset is 16 words of 24 bits. The live registers have the same layout.

| No. | Content |
| --- | --- |
| 0 | TENSION; 0.25 is concert pitch |
| 1, 2 | decay: `a0` and `sigk1`; always change both |
| 3 | CHAOS |
| 4 | ceiling for stability, 0.451 |
| 5 | left pickup X · RIM (bits 15..8) · STIFFNESS (23..16) |
| 6 | left pickup Y · STRIKE SIZE (15..8) · HARDNESS (23..16) |
| 7 | right pickup X · STRIKE X (15..8) |
| 8 | right pickup Y · STRIKE Y (15..8) |
| 9 | bit 0 free edge · 3..1 MATERIAL · 6..4 CHARACTER · 10..7 ANISO · 12..11 source · 22..15 quarter steps of the pickups |
| 10 | effects: switches, drive, tone |
| 11 | chorus: rate, depth, mix |
| 12 | delay: time, mix |
| 13 | delay: feedback, damping, ping-pong; POLISH in bits 6..0 |
| 14 | reverb: decay, damping, mix |
| 15 | reverb: size, diffusion; output level |

Source: 0 and 3 are AUTO, 1 forces MIDI, 2 forces CV.

Delay time: if bit 23 of register 12 is 0, bits 23..8 are samples. If it is 1, bits 22..16 are the tempo minus 60 and bits
15..13 the note length.

## Factory presets

| No. | Name | Damping σ | Edge | CHAOS | Material |
| --- | --- | --- | --- | --- | --- |
| 0 | drum | 18 | fixed | 0 | membrane |
| 1 | gong | 2 | free | 0 | metal |
| 2 | metal plate | 5 | fixed | 0.02 | metal |

All three have STIFFNESS and HARDNESS 0. To hear these, set them in registers 5 and 6; the panel has no knob for them.

## Recall and save

Slots 0 to 2 are read-only, slots 3 to 6 are yours. Recall loads all 16 words in one clock and wins over a write at the same
time. Saving to a factory slot does nothing. New values reach a voice with its [next strike](polyphony.md#what-a-voice-keeps).

**Saved presets are lost on reset or power-off.** They are only in registers of the FPGA. There is no code that writes them to
the board's flash.

The same block without `MUSICAL_MODE` has older presets with raw coefficients. The instrument always uses the musical ones.
