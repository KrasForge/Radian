---
type: architecture
title: "The two custom boards"
description: "What is on the mainboard and the panel board, which files count, how to make changes, and what is missing."
tags: ["hardware", "pcb", "kicad"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-349920f315eb61e02adcd325
    resource: repo://hardware/CURRENT_DESIGN.md
  - id: openwiki-source-1d253f1e9353539ce3e4f39f
    resource: repo://hardware/GUARDED_GENERATORS.json
  - id: openwiki-source-1c0994a5307aad5f0a783698
    resource: repo://hardware/refresh_outputs.py
  - id: openwiki-source-240fe56ac5e865de7884f0f5
    resource: repo://src/rtl/adc_mcp3208.vhd
  - id: openwiki-source-a7fabc354390fd15907bc046
    resource: repo://syn/vivado/arty_synth.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# The two custom boards

Both boards are routed and pass KiCad's design rule check. **Neither has been made.**

| Board | Content |
| --- | --- |
| Mainboard, `hardware/courant/` | FPGA XC7A50T, flash, two oscillators, audio converter PCM5102A, ADC MCP3208, MIDI input, power |
| Panel, `hardware/panel/` | six knobs, encoder, switch, LEDs, five jacks, power input |

They plug into each other with two 20-pin connectors. `hardware/stack/panel-stack.json` is the contract between them.

## 1. Which files count

**The KiCad files count, not the code that once made them:**

- `hardware/courant/deliverables/courant.kicad_pcb`
- `hardware/panel/design/radian_panel.kicad_pcb`

They were repaired by hand after routing. The old scripts (`route.py`, `export.ts` and others) are listed in
`hardware/GUARDED_GENERATORS.json`. Run them only in a copy, or they replace the repaired boards.

After a change in KiCad:

```sh
python3 hardware/refresh_outputs.py
```

It checks both boards, stops on any finding, and writes production files, part lists and pictures. The output is marked as
review only. [`hardware/CURRENT_DESIGN.md`](../hardware/CURRENT_DESIGN.md) has the current state with exact parts.

The mainboard has no KiCad schematic, so nothing compares its schematic with its layout.

## 2. How the mainboard works

- **Power:** 5 V becomes 1.0, 1.8 and 3.3 V. Each converter starts the next one. The last one lets the FPGA start.
- **Clocks:** 100 MHz for the grid and a separate 12.288 MHz for audio, so the sample rate is exact.
- **Knobs and CV:** all eight inputs of the ADC are used: six knobs, pitch and mod. CV inputs take 0 to 5 V.
- **MIDI:** isolated by an optocoupler. Pin 2 of the socket is not connected to ground, on purpose.

## 3. Routing: what to know before doing it again

- The router built into tscircuit fails on this board, and its export for other routers puts all parts on the front.
  `route.py` therefore uses KiCad and Freerouting.
- **Do not mark ground layers as `power` for Freerouting.** It then refuses all connections there, also those to ground. About
  55 connections stayed open and it looked as if the board was too small. `route.py` limits the layers per net class instead.
- Net names must differ in more than upper and lower case. `led0` and `LED0` became one net and shorted four resistors.
  `check.ts` now tests this.
- KiCad's default rules do not fit between the balls of the FPGA. The board needs 0.15 mm tracks and gaps, and 0.25 mm
  holes. The factory must be able to do this.

## Missing before it makes sound

1. **A top level for this board.** The only wrapper, `arty_synth.vhd`, is for the Arty. Nothing connects the ADC block
   `adc_mcp3208.vhd` to the instrument yet; only its testbench uses it.
2. **The [CV scale](cv.md#open-wrong-scale-on-the-custom-board).**
3. A Vivado run for the XC7A50T.
4. Then on the real board: voltages, programming, clocks, audio, heat, fit of the connectors, and the current at 5 V,
   estimated at 0.3 A.

For Eurorack, `hardware/courant/deliverables/courant-eurorack.md` lists what must be added.
