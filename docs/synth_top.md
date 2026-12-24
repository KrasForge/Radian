---
type: architecture
title: "Signal path"
description: "From MIDI and CV to I2S: how notes and presets are combined, what follows the voices, and the two clocks."
tags: ["architecture", "signal-path", "effects", "clock-domains"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-ee4c185da6393cda7fe5c59f
    resource: repo://src/rtl/cdc_word.vhd
  - id: openwiki-source-b74dc48d30b7bd38178a2dea
    resource: repo://src/rtl/fx_chain.vhd
  - id: openwiki-source-4ef210056bbe0404d0c1afed
    resource: repo://src/rtl/synth_top.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Signal path

`src/rtl/synth_top.vhd` is the whole instrument. The board wrapper `syn/vivado/arty_synth.vhd` adds clocks, pins and the
[panel](panel.md).

```mermaid
flowchart LR
  MIDI[midi_frontend] --> SEL[source choice]
  CV[cv_frontend] --> SEL
  PRE[preset_bank] --> MERGE[merge]
  SEL --> MERGE
  MERGE --> VOICES[poly_voices]
  VOICES --> DC[remove DC, gain]
  DC --> FX[fx_chain]
  FX --> CDC[cdc_word]
  CDC --> TX[I2S out]
```

## MIDI or CV

Both work at the same time. In AUTO, the last note-on or gate decides which one plays. A release from the other source still
frees its voice. Register 9 can force one source.

## What comes from where

| Value | Source |
| --- | --- |
| pitch | note table × TENSION of the preset |
| strike level | MIDI velocity, or a fixed level for CV |
| CHAOS | preset + mod CV, scaled with pitch and material |
| decay, stability ceiling, material, strike, pickups, edge | preset |

## After the voices

1. A filter at 20 Hz removes DC, and the level goes up by 2⁵ = 32.
2. Effects: drive, tone, chorus, delay, reverb, POLISH (equaliser, width, compressor, limiter).
3. With the effects' master switch off, the signal passes unchanged after a short crossfade of 128 samples.

Changes to the effects glide, so a preset change does not click. The delay is at most 500 ms, also when set by tempo.

## Two clocks

| Clock | Runs |
| --- | --- |
| `sys_clk`, 100 MHz | notes, presets, grids, effects |
| `bclk`, from the 12.288 MHz audio clock | I2S |

The FPGA generates the clocks for the converter. Only these signals cross:

- **The start of each sample.** `sample_strobe` brings the I2S word clock into `sys_clk`. It starts one frame of the grid.
- **The finished stereo sample.** `cdc_word` holds the data still and sends one flag through two flip-flops. The receiver
  reads the data only after the flag has arrived. This is safe if words are far apart; here there is one per sample.
- **MIDI input** goes through two flip-flops.

Both sides share one reset. That is fine in simulation; a real build should synchronise it for each clock.

The input of the converter is not used: the instrument only produces sound.
