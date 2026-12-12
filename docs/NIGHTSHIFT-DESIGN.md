# NIGHTSHIFT

NIGHTSHIFT is a genre-focused FM-1 firmware configuration and development track, built on Optimist. The target is a self-contained groovebox for jungle, drum & bass, UK garage / 2-step, grime, techno and electronic music.

## Product goals

- Make break chopping and rearrangement a first-class workflow, with Amen-style breaks as an initial use case.
- Sequence drums, bass and melodic parts together on the FM-1; no external synthesizer should be required for the core workflow.
- Provide useful sub-bass, FM bass, Reese and evolving/wobble bass sounds.
- Support swing, shuffle, syncopation, pattern chaining and song-length arrangements.
- Include resampling and practical sample-based workflows where the hardware and existing platform allow them.
- Give the interface a vivid, playful, handheld-console character without sacrificing readability.

## Confirmed platform foundations

Optimist already provides a modular C firmware architecture, a builder that controls which features are compiled in, a sequencer, synth engines, a dedicated drum track, effects, sample handling, pattern/section and song facilities, and a browser-based builder/editor/simulator/installer.

The existing source tree documents a SLICE engine and break/sample slicing support. SLICE can use its built-in BREAK material or user sample slots, and offers 4 / 8 / 16 / 32 equal slices or AUTO onset slicing. It supports forward/reverse playback, one-shot/gate/loop modes, pitch, decay and tone. The engine is played from keys and the sequencer. This is a strong starting point; NIGHTSHIFT should improve the performance workflow rather than duplicate the slicer.

The existing sequencer has three synth tracks (up to four notes per step) and a dedicated fourth drum track with 16 lanes. The tracks share transport and swing, and the code includes pattern/arrangement and sequencing tools. A SLICE engine can therefore occupy a synth part while another part plays a bass or melody, with drums on track four. The first profile is designed around this existing architecture.

## First NIGHTSHIFT build profile

`config/profiles/nightshift.config` is the first NIGHTSHIFT-specific build configuration. It is deliberately conservative and is not published as a release profile yet.

It enables:
- ANALOG 2 for subtractive synth duties.
- FM6 with bass, keys and pads voice packs for FM bass and melodic sounds.
- SLICE for break chopping.
- The built-in drum synth for the dedicated drum track.
- The dedicated drum track and its built-in synthesized kits.
- Per-project patterns/scenes and note generators.
- USB audio, save-while-playing and CPU guard.

The earlier draft listed several sequencer switches that are not present in this version of the builder registry; those unsupported entries were removed. The profile is now aligned to the registry, but it still needs the builder's real validation, budget estimate and a successful compile.

This is a configuration target, not proof that the resulting firmware fits or works. Its exact flash, SRAM, pool and CPU costs still need to be measured. The builder's configuration validation and host tests must be run before the profile can be treated as build-ready.

## Hardware and build constraints

The target is the M-VAVE FM-1. Every feature must fit its flash, RAM, audio CPU and storage budgets. A full-resolution, long Amen sample may not fit in the available sample storage, so break length, slicing strategy, sample format and storage location must be measured before promising a particular workflow.

The user's device has a Puya P25Q80 flash chip (1 MiB) and M-Bootloader 2.4. A complete stock flash backup was made and copied to a second location. CHOPPAH is currently installed and working. No NIGHTSHIFT image has been built or flashed.

The repository's build documentation says native builds are supported on macOS arm64 and Linux x86-64 with the pinned pi32v2-llvm toolchain and SDK files. The user's MacBook Air M1 is a supported host in principle, but a real build and tests must be run before claiming a working firmware image. The release build also depends on the fm1-base submodule; the Optimist classic build is documented as an alternative that does not need that submodule.

## Development principles

1. Keep work on the `nightshift` branch; do not write to the upstream repository or change maintainer-owned shipped profiles.
2. Preserve upstream licensing and provenance for every reused component.
3. Prefer small, testable changes behind builder items, following the project's contribution rules.
4. Measure flash, RAM, pool, RAM-code and audio CPU costs; do not guess that a feature fits.
5. Validate on host tests and the emulator before asking for device testing.
6. Do not flash the user's FM-1 until a build is verified, the install path is understood, and the user explicitly agrees.

## Next implementation milestones

1. Validate and measure the initial profile; trim it if required by the actual budgets.
2. Map the current SLICE controls to a fast live-chopping workflow and identify the missing controls/UX.
3. Implement the smallest high-value SLICE workflow improvements, with host tests where possible.
4. Add genre-oriented starter kits, bass patches and patterns only after the sound engines and memory budgets are confirmed.
5. Iterate on the visual identity and song workflow after the core music-making path is stable.

## Current status

- Repository fork: `shehanclements/optimist`
- Development branch: `nightshift`
- NIGHTSHIFT profile corrected to use registered builder keys; a branch-only GitHub Actions workflow now attempts validation and a classic-target build
- Validation/build result: pending; no successful compile is claimed yet
- Device: CHOPPAH installed; stock backup retained separately
- NIGHTSHIFT firmware: not yet built or installed
