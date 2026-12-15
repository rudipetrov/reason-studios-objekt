<h1 align="center">Reason Studios Objekt - Modal Synthesis Instrument Designer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1f6feb?style=flat&labelColor=24292e" alt="Version 2026"></p>
​
<p align="center"><i>Reason Studios Objekt - modal synthesis, physical modeling, node editor, rack plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reason Studios Objekt on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Windows 10/11 Download</h2>

<p align="center">
  <a href="https://rudipetrov.github.io/reason-studios-objekt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a modal bank browser panel inside the node editor that previews resonator sets before assigning them to the excitation graph.
* Fixed an audio dropout that occurred when dragging resonator nodes while Reason's DSP load meter exceeded 80 percent.
* Improved render time for the modal solver by roughly 30 percent on presets with more than 96 partials.
* Changed the patch format to `.objekt` revision 3, with automatic conversion of revision 2 files on load.
* Updated the bundled resonator library with 48 new material models covering struck metal, glass, and membrane bodies.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Modal bank browser, solver speedup, 48 material models |
| 2026.1 | 2026-01-22 | Excitation mixer rework, undo history, `.objekt` rev 3 |
| 2025.4 | 2025-11-06 | Node editor zoom, snap to grid, partial damping curve |
| 2025.3 | 2025-09-15 | Rack extension sidechain input, preset tagging, CPU fixes |
| 2025.2 | 2025-07-03 | Membrane resonator node, MIDI learn, Windows 11 render fix |

## Core features

* Builds physical-modeling instruments from excitation sources and modal resonator banks wired in a visual node editor.
* Runs as a rack plugin inside Reason, with per-instrument patching saved alongside the project file.
* Models strike, pluck, bow, and friction excitations with adjustable contact geometry and material response.
* Supports up to 128 modal partials per resonator node, with independent frequency, decay, and damping curves.
* Includes a resonator library organized by material, body size, and coupling type.
* Offers a built-in body post-process stage for resonance coloring, saturation, and stereo spread.
* Handles MIDI note mapping, velocity scaling, and per-node modulation from the rack's modulation bus.
* Ships with a preset set of instruments and a blank rack starter for building patches from scratch.

## Migration from previous versions

Version 2026.2 keeps the `.objekt` revision 3 patch format introduced in 2026.1, so patches authored in that release open without conversion. Instruments made in 2025.x releases are converted on first load, and the previous node graph topology is rebuilt, which means custom modulation routings between excitation and damping stages need to be reconnected by hand. The old resonator library folder `Documents\Reason Studios\Objekt\Resonators` is no longer read, and any user resonator sets stored there must be moved.

Upgrade by running the 2026.2 installer over your existing installation, then opening one 2025.x patch and confirming the node graph converted correctly before proceeding. Back up `Documents\Reason Studios\Objekt` and your Reason project files first, then copy any custom resonator sets into the new `Resonators\Users` folder. Preset tags and favorites are preserved automatically through the patch store migration that runs on first launch.

## FAQ

### Does Objekt still load instruments saved from the 2025 releases?

Yes. The plugin converts 2025.x patches on load, rebuilds the node graph, and saves the result in `.objekt` revision 3. Custom modulation cables between excitation and damping nodes are the only routing that is not carried over automatically.

### Can I share instruments with people on an older version?

Only if both sides run 2026.2. Patches saved in revision 3 will not open in 2025.x builds, so export a flattened sample-based version from the instrument menu if you need to send something backward.

### Where do custom resonator sets live after the update?

In `Documents\Reason Studios\Objekt\Resonators\Users`. The old `Resonators` folder at the same level is ignored as of 2026.2, so move any sets from there before opening the plugin.
​
### How do I free up CPU with large modal banks?

Set the solver quality per resonator node instead of globally, raise the damping floor above 0.001, and disable partials above the audible range of the instrument's lowest playable note.

## Notes

Reason Studios and Objekt are trademarks of Reason Studios AB. This page documents release history for the Windows rack plugin build and is not affiliated with or endorsed by Reason Studios. Version numbers and dates reflect the Windows release channel.

<!-- m:e975412dd9 -->
