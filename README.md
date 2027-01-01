# MKM Ultimate Instruments

A standalone project for the MKM sample-based virtual instrument suite.

## Current development

The native Windows project is in native-vst3/. It is built with C++ and JUCE as a VST3 plugin and standalone Windows application.

## Planned instrument families

- Drums and percussion: Hip-Hop, Amapiano, Afrobeat, Trap, Gospel, Blues & R&B
- Piano and keys
- 808 and bass
- Strings and guitars
- Choir and voices
- Synths and pads
- Traditional instruments and sound effects

## Build

GitHub Actions workflow: .github/workflows/windows-vst3.yml.

The workflow builds Windows x64 VST3 and standalone artifacts. A successful code build does not mean the full professional sample library is included; sound-library licensing and production-quality multisamples remain separate tasks.

## Sample library

The current engine can load user-provided WAV, AIFF, FLAC and OGG samples from a folder. Only samples with appropriate usage rights should be added or distributed.