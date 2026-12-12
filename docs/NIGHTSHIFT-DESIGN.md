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

The existing source tree documents a SLICE engine and break/sample slicing support. The NIGHTSHIFT work should extend and integrate these existing capabilities rather than duplicate them blindly.

## Hardware and build constraints

The target is the M-VAVE FM-1. Every feature must fit its flash, RAM, audio CPU and storage budgets. A full-resolution, long Amen sample may not fit in the available sample storage, so break length, slicing strategy, sample format and storage location must be measured before promising a particular workflow.

The user's device has a Puya P25Q80 flash chip (1 MiB) and M-Bootloader 2.4. A complete stock flash backup was made and copied to a second location. CHOPPAH is currently installed and working. No NIGHTSHIFT image has been built or flashed.

The repository's build documentation says native builds are supported on macOS arm64 and Linux x86-64 with the pinned pi32v2-llvm toolchain and SDK files. The user's MacBook Air M1 is a supported host in principle, but a real build and tests must be run before claiming a working firmware image.

## Development principles

1. Keep work on the `nightshift` branch; do not write to the upstream repository or change maintainer-owned shipped profiles.
2. Preserve upstream licensing and provenance for every reused component.
3. Prefer small, testable changes behind builder items, following the project's contribution rules.
4. Measure flash, RAM, pool, RAM-code and audio CPU costs; do not guess that a feature fits.
5. Validate on host tests and the emulator before asking for device testing.
6. Do not flash the user's FM-1 until a build is verified, the install path is understood, and the user explicitly agrees.

## First development milestones

1. Audit the existing SLICE, sampler, sequencer, drum and synth paths; map what already works together.
2. Define a practical first NIGHTSHIFT build profile that fits the device and supports break + bass + melody simultaneously.
3. Improve the break-chopping performance workflow and add the smallest missing integration needed for the first usable prototype.
4. Add genre-oriented starter kits, bass patches and patterns only after the sound engines and memory budgets are confirmed.
5. Iterate on the visual identity and song workflow after the core music-making path is stable.

## Current status

- Repository fork: `shehanclements/optimist`
- Development branch: `nightshift`
- Device: CHOPPAH installed; stock backup retained separately
- NIGHTSHIFT firmware: not yet built or installed
