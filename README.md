<h1 align="center">N Track Studio 10 Suite - Multitrack Recording and Mixing for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>N Track Studio 10 Suite - multitrack recording, mixer snapshots, effects chain, audio mixing software</i></p>

<p align="center"><img src="./assets/cover.png" alt="N Track Studio 10 Suite on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://pixelowlbit661.github.io/n-track-studio-10-suite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-track freeze rendering to the Track menu, which flattens effects and automation to a single audio clip.
* Fixed a crash when reopening projects that contained more than 32 mixer snapshots.
* Improved waveform redraw speed during zoom on long 96 kHz sessions.
* Removed the legacy DirectX plug-in scanner from the Preferences dialog.
* Updated the bundled effects chain to version 4.2, adding a new gate and de-esser.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 10.4.2 | 2026-02-18 | Track freeze rendering, snapshot crash fix, faster waveform redraw |
| 10.4.1 | 2026-01-27 | Snapshot recall fix, effects chain 4.2, ASIO buffer defaults |
| 10.4.0 | 2025-12-09 | Mixer snapshot folders, 96 kHz export fix, new de-esser |
| 10.3.4 | 2025-11-04 | WAV export metadata, crash on project close, UI scaling |
| 10.3.3 | 2025-10-14 | Latency compensation fix, undo history limit raised |

## Core features

* Track-based recording workflow with unlimited audio and MIDI tracks per project.
* Bundled effects chain with EQ, compression, reverb, delay, and gate modules.
* Mixer snapshots that store and recall full channel strip states per song section.
* Multichannel audio export to WAV, FLAC, and MP3 with per-track stems.
* Punch recording, loop recording, and take management inside the arrangement view.
* Automation lanes for volume, pan, effect parameters, and snapshot recall.
* VST2 and VST3 host support with per-track plug-in chains and offline rendering.
* Project templates and track presets stored in the local user profile folder.
​
## Migration from previous versions

Version 10 stores projects in the `.nts10` container format, which replaces the `.nts9` project file used by earlier releases. Settings moved from the registry to `%APPDATA%\NTrackStudio10\settings.json`, and the legacy DirectX plug-in host was removed, so projects that rely on DirectX effects load with those effects bypassed until they are replaced.

To upgrade, export or archive any `.nts9` projects you still need to open later, then run the version 10 installer over the existing install. On first launch, use File > Import Settings to pull track presets, mixer snapshots, and key bindings from the previous version's profile folder before opening migrated projects.

## FAQ

### Why do my old DirectX plug-ins show as bypassed in version 10?
The DirectX plug-in host was removed in the 10 line, so those inserts load in a bypassed state. Replace them with VST equivalents on the same track, then save the project to clear the bypass flag.

### Can I recall a mixer snapshot while recording is running?
Snapshot recall is blocked while transport is in record mode to avoid parameter jumps in the input path. Stop recording, recall from the Snapshots panel, then resume.

### Where are my mixer snapshots stored after the upgrade?
Snapshots live inside the `.nts10` project file itself. Existing snapshots are converted on first save, and the Snapshots panel gains folder grouping starting in 10.4.0.

### Does track freeze rendering keep the original track intact?
Yes. Freeze rendering writes a flattened audio clip to a new slot on the track and mutes the live effect chain instead of deleting it, so unfreezing restores the editable chain.

## Notes

Windows and the Windows logo are trademarks of Microsoft Corporation. VST is a trademark of Steinberg Media Technologies GmbH. N Track Studio 10 Suite is a product of its respective developer and publisher, and all other trademarks remain the property of their owners.

<!-- m:c801b45621 -->

