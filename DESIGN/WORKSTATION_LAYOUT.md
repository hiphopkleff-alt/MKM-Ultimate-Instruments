# MKM Ultimate Instruments — Workstation Interface Specification

## Design direction
Use the *workflow concept* of a multi-part workstation instrument: a persistent sound browser, a central instrument/editing area, quick access to mixer and sequencer pages, and a playable keyboard. This is an original MKM interface. Do not copy Purity's artwork, screenshots, graphics, exact layout, typography, or proprietary visual assets.

## MKM identity
- Product name: MKM Ultimate Instruments.
- Original MKN/MKM Cube logo: low-opacity watermark behind the main interface.
- The same original Cube mark is the application icon and installer icon.
- Dark charcoal interface with restrained gold highlights; no bright white panels.
- The interface must remain readable at different Windows display scaling settings.

## Main workstation structure
1. **Top bar:** MKM identity, current preset/patch name, preset navigation, and page selectors.
2. **Left browser:** searchable, expandable instrument families and folders. Preserve the complete MKM folder tree below. Selecting a folder lists its patches; selecting a patch loads it and updates the current patch display.
3. **Central work area:** context-sensitive instrument page. Show the selected instrument/kit, editable sound controls, and per-instrument parameters.
4. **Right-side controls:** selected part controls and effects access. Keep controls functional and clearly labelled.
5. **Bottom keyboard:** velocity-aware virtual MIDI keyboard with octave/scroll controls. It must play the selected part and reflect incoming MIDI notes.
6. **Mixer page:** 16 parts, each with patch, mute/solo, volume, pan, output assignment, and send levels. Master controls remain separate.
7. **Sequencer page:** pattern/step sequencing and transport, developed as a distinct page.
8. **Setup page:** sample-library location, audio/MIDI information, and application preferences.

## Required MKM instrument browser tree
- **DRUMS**
  - Hip-Hop
  - Amapiano
  - Afrobeat
  - Blues & R&B
  - 3-beat
  - Trap
  - Gospel
  - Each kit supports Kick, Snare, Clap, Closed Hi-hat, Open Hi-hat, Shaker, Tambourine, Rim, and additional percussion parts.
- **PIANO & KEYS**
  - Grand Piano
  - Electric Piano
  - Upright Piano
  - Organ
- **808 & BASS**
- **STRINGS**
- **GUITARS**
- **CHOIR & VOICES**
- **BRASS**
- **WOODWINDS**
- **SYNTHS & PADS**
- **TRADITIONAL**
- **SOUND EFFECTS**

The browser must be expandable/searchable and must not flatten, rename, remove, or replace these user-defined families and genre folders.

## Functional requirements
- Browser selection, patch loading, preset navigation, audition, keyboard, mixer controls, and page navigation must perform real actions; no decorative controls pretending to work.
- Keep the 16-part architecture and allow each part to retain its own selected patch and settings.
- Sample folders remain user-owned and independently loadable. Do not claim factory content is included until a licensed, redistributable sample library is actually bundled.
- Use royalty-free or properly licensed samples only.
- Keep audio-thread work real-time safe: sample loading and patch changes must not cause unsafe concurrent mutation of the active synthesiser.
- The installer and app must use the original Cube icon and install the VST3 and standalone application with clear destinations.

## Implementation order
1. Establish the workstation shell and navigation.
2. Implement the hierarchical browser without changing the folder tree.
3. Add functional per-part selection and patch loading.
4. Add the virtual keyboard and audition path.
5. Build the 16-part mixer.
6. Build the sequencer and setup pages.
7. Integrate licensed sample content and verify every patch.
8. Test VST3 loading and MIDI/audio behaviour in supported DAWs.
