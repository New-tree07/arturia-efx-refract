<h1 align="center">Arturia Efx Refract - Layered Modulation Effects Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Arturia Efx Refract - audio splitting plugin, pitch shifting effect, layered modulation VST, spectral recombination</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Arturia Efx Refract on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Windows Installer</h2>
​
<p align="center">
  <a href="https://new-tree07.github.io/arturia-efx-refract/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a Band Split editor that lets you drag split points across up to eight frequency bands and audition each band in isolation.
* Fixed a pitch tracking bug that caused octave jumps when the input signal dropped below 60 Hz.
* Improved recombination latency by roughly 30 percent, so the wet signal now aligns with dry audio in a single host buffer.
* Removed the legacy VST2 wrapper from the Windows installer; VST3 and AAX are the supported formats.
* Added a preset migration dialog that converts Efx Refract 2.x banks when they are dropped onto the plugin window.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.1.0 | 2025-06-18 | Band Split editor, pitch tracking fix, lower latency |
| 3.0.2 | 2025-04-02 | Windows 11 ARM build, crash on close fix |
| 3.0.1 | 2025-03-11 | Preset migration dialog, undo stack for band edits |
| 3.0.0 | 2025-02-25 | Eight-band engine, new modulation matrix, VST3 only |
| 2.7.4 | 2024-12-09 | MIDI CC reassignment, installer cleanup, HiDPI scaling |

## Core features
​
* Split incoming audio into up to eight frequency bands with adjustable crossover slopes.
* Transpose each band independently across four octaves in semitone and cent steps.
* Modulate band pitch, gain, and pan from eight assignable LFOs and two envelope followers.
* Recombine bands in series, parallel, or mid/side routing before the output stage.
* Save and recall full band configurations through the host preset browser or the built-in preset library.
* Sync LFO rates to host tempo as divisions from 1/16 to 8 bars, or run them free at 0.01 Hz to 20 Hz.
* Route MIDI note and CC input to band pitch and modulation depth for played effects.
* Resize the plugin window from compact strip to full panel without clipping meters or curve editors.

## Migration from previous versions

Version 3.0 moved the preset store to a new XML-based format and dropped VST2 support, so 2.x banks no longer load automatically and any VST2 project references need to be replaced with the VST3 instance. The old `.fxref2` bank files remain on disk and are left untouched.

To upgrade, back up your existing presets folder under `C:\ProgramData\Arturia\Efx Refract\Presets` before running the 3.1.0 installer. After launch, open the preset browser, choose Import Legacy Bank, and point it at the backup folder; the migration dialog converts each 2.x bank to the new format and reports any bands that could not be mapped.

## FAQ

### Why does Efx Refract 3.1 report higher CPU use on my project?

The eight-band engine processes every band independently, so a project saved with fewer active bands can still allocate the full engine when first loaded. Disable unused bands in the Band Split editor to recover headroom.

### Can I keep using my 2.x presets in a session that has the VST2 instance?

No. The VST2 wrapper was removed in 3.0, so hosts will flag the plugin as missing. Load the VST3 build and reassign it in the host's plugin replacement dialog, then import the matching 2.x bank.

### Does the pitch shifter follow MIDI notes sent from my DAW?

Yes, when MIDI Note mode is enabled in the Routing panel, each band tracks incoming notes with a configurable glide time in milliseconds.

### Where are the band split crossover slopes saved?

Crossover slopes are stored per preset, not globally. Changing slope on one preset does not affect others, and the default for new presets is 24 dB per octave.

## Notes

Efx Refract is a trademark of Arturia. Windows is a trademark of Microsoft Corporation. VST is a trademark of Steinberg Media Technologies GmbH. All other product names and marks are the property of their respective owners. Plugin behavior depends on host application support for VST3 and AAX.

<!-- m:5f06014a02 -->
