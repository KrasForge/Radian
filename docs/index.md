---
okf_version: "0.3"
---

# Files

- [The two custom boards](board.md) - What is on the mainboard and the panel board, which files count, how to make changes, and what is missing.
- [What CHAOS does](chaos_characterization.md) - The non-linear term in practice: brightness, the route into chaos, aliasing, and how the control is scaled.
- [CV input](cv.md) - Pitch, gate and modulation by control voltage, the calibration, and an open problem on the custom board.
- [The equation and its stability](derivation.md) - How the wave equation becomes one update per node, and why the clamp at 0.451 keeps it stable.
- [Deviations and open points](deviations.md) - What is proven only in simulation, where the hardware differs from the reference model, and known gaps.
- [Exciters: mallet and strike shapes](exciters.md) - How a strike reaches the surface: shaped strikes, the physical mallet and its HARDNESS, and what is only a study.
- [Fixed-point arithmetic (Q1.23)](fixed_point_analysis.md) - The number format, what was measured against floating point, and the rules that keep the sound clean.
- [Materials, stiffness and anisotropy](materials_stiffness.md) - How a membrane becomes a plate, what each MATERIAL code changes, and how stiffness lowers the stability limit.
- [MIDI input and pitch](midi.md) - How MIDI notes become exact pitches on the grid, and which messages are understood.
- [Front panel](panel.md) - Six knobs, the encoder and the PLAY/EDIT switch, and why a knob sometimes does nothing at first.
- [Polyphony](polyphony.md) - How notes get a voice, what happens when all are busy, and what a voice keeps from the moment it is struck.
- [Presets and registers](presets.md) - The 16 registers, the factory presets, and saving, which does not survive a reset.
- [Radian quickstart](quickstart.md) - What Radian is, how to run its tests, what has and has not been proven, and where to read on.
- [Resource budget](resource_budget.md) - How many DSP blocks each part needs, which FPGA fits what, and how reliable these numbers are.
- [Signal path](synth_top.md) - From MIDI and CV to I2S: how notes and presets are combined, what follows the voices, and the two clocks.
- [Testing and reference models](testing.md) - Which testbench covers what, how golden traces are made, and how to render sound from the design.
- [Timing budget and oversampling](timing_budget.md) - How many clocks a sample allows, what each kind of grid needs, and what this means for latency.
- [Timing closure and Arty bring-up](timing_closure.md) - Building for the Arty A7: constraints, the build that fails on bad timing, clocks for the converter, and first checks.
