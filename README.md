<p align="center">
  <img src="https://raw.githubusercontent.com/grafite-audio/.github/aabe26ed279988179a41feec856d4526bb9e32b2/profile/assets/components/synth.svg" alt="grafite-synth component icon" width="120">
</p>

# grafite-synth

Part of the [GRAFITE Audio](https://github.com/grafite-audio) ecosystem.

Modular software synthesizer powered by GRAFITE.

> **Status: Planned — not yet implemented.**
>
> This repository reserves a place in the GRAFITE ecosystem. It contains
> no implementation, buildable package or release. Active development
> remains in the core repository.

## Purpose

A standalone software instrument built on the GRAFITE processing framework.

## Intended scope

- MIDI-controlled synthesis.
- reusable oscillator, filter and envelope components.
- modulation and routing.
- an instrument frontend.

## Architectural direction

The synthesizer should reuse libgrafite and may provide instrument-specific DSP modules. The voice architecture, GUI toolkit and supported synthesis methods are not yet finalized.

The scope is provisional and depends on the maturity of the core interfaces.
Package licensing, versioning and dependencies will be defined before
implementation.

## Related resources

- [GRAFITE Audio](https://github.com/grafite-audio)
- [Core framework](https://github.com/grafite-audio/grafite)
- [Architecture](https://github.com/grafite-audio/grafite/blob/develop/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/grafite-audio/grafite/blob/develop/docs/ROADMAP.md)
