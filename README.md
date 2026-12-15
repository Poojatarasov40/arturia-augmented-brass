<h1 align="center">Arturia Augmented Brass - Hybrid Brass Instrument Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Arturia Augmented Brass - brass VST plugin, sampled brass layers, synthesis engine, preset library, Windows 10/11</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Augmented Brass on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Setup Button</h2>

<p align="center">
  <a href="https://poojatarasov40.github.io/arturia-augmented-brass/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a Layer Balance macro to the Morph page so sampled brass and the synthesis engine can be crossfaded from a single assigned control.
* Fixed a crash that occurred when recalling presets saved with a custom sample folder path after the library had been relocated.
* Improved voice allocation in the modulation matrix, reducing note stealing on dense polyphonic passages by roughly 15%.
* Removed the legacy 32-bit VST2 build from the Windows package; only VST3 and AAX installers are produced now.
* Updated the embedded Arturia Software Center dependency to 2.9.4 for license refresh handling on Windows 11 24H2.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Layer Balance macro, preset path crash fix, voice allocation tuning |
| 2026.2 | 2025-11-04 | New 12 presets, envelope UI refresh, VST3 scanner fix |
| 2026.1 | 2025-08-21 | Reworked morph engine, MIDI learn rewrite, sample cache speedup |
| 2025.4 | 2025-04-09 | Brighter preset browser, undo for macro edits, AAX stability |
| 2025.3 | 2024-12-12 | Initial 2025 cycle, 8 presets added, project recall fix |

## Core features
​
* Blend up to two sampled brass layers with a two-oscillator synthesis engine per voice.
* Ships with 50 presets organized into two banks: orchestral brass sections and processed hybrid textures.
* Macro controls cover morph, brightness, layer balance, and reverb amount, each assignable to MIDI CC.
* Arpeggiator and step sequencer run per instance with sync to host tempo.
* Built-in effects chain includes EQ, chorus, delay, and convolution reverb with brass impulse responses.
* Modulation matrix with 8 slots routes envelopes, LFOs, and velocity to engine parameters.
* Loads as VST3 and AAX in 64-bit Windows DAWs; resizable interface scales cleanly up to 4K displays.
* Preset browser supports user tags, favorites, and drag and drop of .augbrass preset files.

## Migration from previous versions

The 2026.1 release changed the internal preset format, so user presets saved as .augbpreset in 2025.x builds must be re-saved before they load with full macro assignments. The old "Sync Mode" switch on the Arpeggiator panel was removed and its behavior now lives in the sequencer's Clock Source menu, defaulting to Host.

Before upgrading, back up your user preset folder, typically under Documents\Arturia\Augmented Brass\Presets. Install 2026.3 over the existing version through Arturia Software Center, then reopen each custom preset, confirm the macro routings, and re-save it as .augbrass. Existing DAW projects load unchanged; hosts that still reference the removed VST2 path should be rescanned for the VST3 build.

## FAQ

### Do my 2025 projects recall correctly after the update?
​
Yes. Project state including macro values, sequencer patterns, and modulation matrix slots loads unchanged. Only user presets saved in the old .augbpreset format need to be re-saved once, as described in the migration section.

### Why is there no VST2 version in the installer anymore?
​
The 32-bit and 64-bit VST2 builds were retired starting with 2026.3. Arturia has standardized on VST3 and AAX for Windows hosts, and current DAW releases on Windows 10/11 support VST3 natively.

### Can I run two instances with different layer balances?

Yes. Each instance keeps its own macro state, including the Layer Balance macro, so you can assign a different balance per track or per MIDI channel inside one instance through the multi-timbral mode.

### Where are user presets stored after the upgrade?

User presets live in Documents\Arturia\Augmented Brass\Presets as .augbrass files. The location did not change in 2026, but files saved by 2025.x builds are read only after being re-saved in the current format.

## Notes

Arturia and Augmented Brass are trademarks of Arturia. Windows is a trademark of Microsoft Corporation. This page documents release history for the Windows build and is not affiliated with or endorsed by Arturia.

<!-- m:6d2a528c72 -->

