---
type: guide
title: "Front panel"
description: "Six knobs, the encoder and the PLAY/EDIT switch, and why a knob sometimes does nothing at first."
tags: ["panel", "controls"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-0688bfd65534cf7cf03aea87
    resource: repo://src/rtl/panel_ctrl.vhd
  - id: openwiki-source-a7fabc354390fd15907bc046
    resource: repo://syn/vivado/arty_synth.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Front panel

| Knob | PLAY | EDIT, page SURFACE |
| --- | --- | --- |
| TENSION | tension | ANISO, middle is even |
| DECAY | decay | RIM, fixed to free |
| CHAOS | chaos | STRIKE SIZE |
| DRIVE | drive | STRIKE X |
| DELAY | delay | STRIKE Y |
| REVERB | reverb | CHARACTER |

| | PLAY | EDIT |
| --- | --- | --- |
| turn the encoder | choose a preset | choose a page |
| press it briefly | load the preset | nothing |
| hold it (0.5 s at 100 MHz) | save | nothing |
| LEDs | voices that are held | page |

The switch chooses between PLAY and EDIT. There is only one page now; up to four are possible.

## "The knob does nothing"

This is intended. After a reset, a recall, or a change of mode or page, the position of a knob does not match the stored
value. To avoid a jump, a knob works only after it has passed the stored value once.

Knobs change the live registers. Voices use them from their [next strike](polyphony.md).

STIFFNESS, HARDNESS and MATERIAL have no knob. They come with a [preset](presets.md), and saved presets are lost on reset.
