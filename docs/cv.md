---
type: integration
title: "CV input"
description: "Pitch, gate and modulation by control voltage, the calibration, and an open problem on the custom board."
tags: ["cv", "eurorack", "input"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-240fe56ac5e865de7884f0f5
    resource: repo://src/rtl/adc_mcp3208.vhd
  - id: openwiki-source-8b13680251f1d1bc8ffd2ec3
    resource: repo://src/rtl/cv_frontend.vhd
  - id: openwiki-source-4ef210056bbe0404d0c1afed
    resource: repo://src/rtl/synth_top.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# CV input

| Input | Effect |
| --- | --- |
| pitch, 1 V per octave | note, rounded to a semitone, from the same [table](midi.md#pitch) as MIDI |
| gate, rising | strike with a fixed level (velocity 100) |
| gate, falling | release |
| mod | CHAOS from 0 to 0.3; negative values count as 0 |

Because pitch is rounded to semitones, slides and vibrato do not work.

## Calibration

```text
note = 69 + (value − CV_OFFSET) × CV_SCALE / 2^CV_SHIFT
```

The defaults (`CV_SCALE` 192, `CV_SHIFT` 16) fit a converter with 4096 steps per volt. 0 V gives A4.

## Open: wrong scale on the custom board

The converter of the [custom board](board.md) gives 819.2 steps per volt. For that, `CV_SCALE` must be 960. But `synth_top`
does not pass this setting on: it uses the defaults. With them, one volt gives 2.4 semitones instead of 12.

Before the board is used, `synth_top` needs `CV_SCALE`, `CV_SHIFT` and `CV_OFFSET` as generics. The input takes 0 to 5 V, so
the offset also decides which notes are in reach.
