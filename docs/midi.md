---
type: integration
title: "MIDI input and pitch"
description: "How MIDI notes become exact pitches on the grid, and which messages are understood."
tags: ["midi", "pitch", "input"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-b13500c8e8bf6ba64ed0c932
    resource: repo://src/rtl/midi_frontend.vhd
  - id: openwiki-source-2942238a0c3a20bba6c8b670
    resource: repo://src/rtl/musical_pkg.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# MIDI input and pitch

The input is serial MIDI at 31,250 baud. Note-on, note-off and running status are understood; note-on with velocity 0 counts
as note-off. Other messages are ignored. There is no pitch bend, sustain pedal or program change.

A note starts on the next audio sample.

## Pitch

A grid with few nodes is not a continuous surface, so its tone does not follow the simple formula. The table solves the
grid's own equation:

$$\gamma^2 = \frac{4\,\sin^2(\pi f / (f_s \cdot OS))}{\lambda}$$

$\lambda$ belongs to the lowest tone of the grid. It depends on the size and on a fixed or free edge. The table for all 128
notes is computed when the design is built; the hardware only looks up.

`pitch_calibration_tb` requires an error below 5 cents for 110 to 880 Hz, with different sizes, sample rates and
oversampling. Very high notes are limited to $\gamma^2 = 0.45$.

[TENSION](presets.md) multiplies the result. 0.25 is concert pitch. The panel covers about one octave down and up.

If you change the size, `OS` or sample rate, pass it to every block. `synth_top` does this for you.

## Velocity

Velocity sets only the force of the strike. Earlier it also raised CHAOS; now `ALPHA_MAX` is 0 by default here.
`CALIBRATED_PITCH=false` brings back the old direct mapping, for experiments.
