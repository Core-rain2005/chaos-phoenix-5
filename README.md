<h1 align="center">Chaos Phoenix 5 - Fire, Smoke, and Liquid Simulation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Chaos Phoenix 5 - fire simulation, smoke simulation, liquid simulation, 3ds Max, Cinema 4D</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chaos Phoenix 5 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Grab the Installer</h2>

<p align="center">
  <a href="https://core-rain2005.github.io/chaos-phoenix-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a foam and splashes render mode for the FLIP solver that writes separate foam particles to OpenVDB files for meshing in 3ds Max and Cinema 4D.
* Improved simulation performance on multi-core Windows workstations with thread scheduling changes to the pressure solver, cutting long smoke sims by roughly 15 percent.
* Fixed a bug where scene files saved with Phoenix 2026.1 lost their Simulation rollout settings after reopening the .max file.
* Updated the bundled OpenVDB library to 12.0.0 so .vdb caches written by current Houdini releases load without conversion.
* Removed the legacy Phoenix FD 4 preset loader from the Simulation menu, since all presets are now stored in the shared preset folder.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-03-12 | Foam and splashes render mode, OpenVDB 12.0.0, faster pressure solver |
| 2026.1 | 2026-01-20 | Liquid source refinements, new presets folder, .max save fix |
| 2025.3 | 2025-11-04 | GPU preview improvements, Cinema 4D 2025 support, cache size reduction |
| 2025.2 | 2025-09-16 | Turbulence force rework, Alembic export fixes, UI layout cleanup |
| 2025.1 | 2025-07-08 | Ocean mesh splash controls, V-Ray 7 support, smoke color corrections |

## Core features

* Simulates fire, smoke, and liquid with the FLIP, grid, and particle solvers in 3ds Max and Cinema 4D.
* Runs simulations with a GPU-accelerated preview and CPU or GPU rendering through V-Ray and Cycles 4D.
* Caches simulations to OpenVDB and Alembic files for playback and rendering on separate workstations.
* Provides foam, splashes, mist, and wetmap channels from a single liquid source.
* Exports simulation caches and meshes as VDB, ABC, and .prt sequences.
* Ships with a preset library for flames, explosions, smoke plumes, and pouring liquids.
* Supports interactive simulation previews inside the 3ds Max viewport and Cinema 4D viewport.
* Includes force objects for turbulence, wind, and mesh-driven drag.

## Migration from previous versions
​
Phoenix 5 writes its caches and presets in the formats introduced with the 2025 series, so scene files saved in Phoenix FD 4 or earlier may load with missing preset references and shifted rollout settings. The legacy preset loader has been removed, and old cache folders under the previous plugin path are no longer scanned.

Before upgrading, back up your scene files and the old preset folder to a separate drive on Windows. Install Phoenix 5 over the existing version, open each scene, then reassign presets from the new shared folder and re-cache any simulations that used the legacy loader. Keep the previous installer available until your scenes open cleanly.

## FAQ

### Does Phoenix 5 run on a workstation with only an integrated GPU?

CPU simulation and caching work on any supported Windows machine. GPU preview and GPU rendering require a supported discrete card, and the plugin falls back to CPU when none is detected.

### Can I load Phoenix 5 caches from an older Phoenix FD 4 project?

VDB and Alembic caches from Phoenix FD 4 load as read-only playback data. Settings tied to the removed preset loader must be reassigned before the scene simulates again.

### How do I move a simulation from 3ds Max to Cinema 4D?

Cache the simulation to OpenVDB or Alembic, then load the cache in Cinema 4D with the Phoenix Cache object. Both packages must be the same annual version to read each other's cache headers.

### Does Phoenix 5 stream simulations to Deadline or other farm controllers?

Simulations submit to Deadline through the 3ds Max and Cinema 4D job scripts. Standalone simulation from the command line is also supported with the Phoenix sim executable.

## Notes

Chaos Phoenix is a trademark of Chaos Software EOOD. 3ds Max is a trademark of Autodesk, Cinema 4D of Maxon, and Windows of Microsoft. Version numbers and release dates reflect the Phoenix 5 release schedule for Windows 10 and Windows 11.

<!-- m:19653d4563 -->

