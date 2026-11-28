<h1 align="center">Ansys Discovery 2026 - Real-Time 3D Design and Simulation for Windows 10/11</h1>

<p align="center"><i>A GPU-accelerated design environment where geometry editing, structural, fluid flow, and thermal studies run in the same session. This page documents system requirements, configuration paths, shortcuts, CLI flags, and fixes for engineers and simulation analysts deploying Discovery 2026 on Windows 10 and Windows 11 workstations.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0969da?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Ansys Discovery 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://smirnovpallavi.github.io/ansys-discovery-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Ansys Discovery 2026 combines direct modeling, interactive exploration, and live physics preview in a single Windows application. The sections below cover deployment-relevant details an administrator or power user needs before rolling it out.

### What It Does

The application runs structural, modal, fluid flow, and thermal solvers interactively on the GPU while the user manipulates geometry, so a design change is reflected in results without launching a separate batch solve. Explore mode handles fast what-if studies; Refine mode hands the same model to the high-fidelity Ansys solver stack.

### Who It Is For

Mechanical design engineers, simulation analysts, and CAE leads who need early-stage trade studies before committing to a full Ansys Mechanical or Fluent run. Seat licensing is managed through Ansys Licensing Settings, so IT owns the install and entitlement configuration.

### What Ships in the Build

The installer deploys Discovery, the SpaceClaim-based geometry kernel, Ansys Licensing Settings, Ansys Customer Excellence helpers, and the shared Ansys platform runtime. A separate high-performance GPU driver package is required for Explore mode and is downloaded independently of the core installer.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 22H2 (64-bit) | Windows 11 23H2 or later (64-bit) |
| CPU | 4-core x86-64, SSE4.2 | 8-core or higher, recent generation |
| RAM | 16 GB | 32 GB or more for assemblies |
| GPU | DirectX 11 capable, 2 GB VRAM | Certified professional GPU, 8 GB+ VRAM, current HPC driver |
| Storage | 20 GB free on system drive | 50 GB free SSD for scratch and cache |
| Display | 1920x1080, 100% scaling | 2560x1440 or higher, 125% scaling or lower |

## Key Features

* **Live physics preview** , resolves structural and thermal results on the GPU while geometry is being edited.
* **Direct modeling kernel** , edits imported CAD without a feature history, using pull, move, and blend tools.
* **Explore and Refine modes** , switches between fast approximate studies and high-fidelity solver runs in one session.
* **Fluid flow preview** , computes internal and external flow fields interactively for early design screening.
* **CAD interoperability** , reads native CATIA, NX, Creo, SolidWorks, and STEP files through Ansys CAD readers.
* **Parametric studies** , sweeps design variables and records result trends in a local study table.
* **GPU solver acceleration** , offloads Explore-mode solves to supported NVIDIA and AMD professional cards.
* **Licensing integration** , binds to Ansys Licensing Settings and supports borrow and checkout from a license server.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Ansys\Discovery 2026\` | Per-user preferences, recent files, and workspace layout |
| `%LOCALAPPDATA%\Ansys\Discovery 2026\Cache\` | GPU shader cache and tessellation cache |
| `%LOCALAPPDATA%\Ansys\Discovery 2026\Logs\` | Session, solver, and licensing log files |
| `%PROGRAMDATA%\Ansys\Discovery 2026\` | Machine-wide defaults and shared template geometry |
| `%PROGRAMDATA%\Ansys\Licensing\` | Ansys Licensing Settings data and server connection info |
| `%PROGRAMDATA%\Ansys\Discovery 2026\GPU\` | Installed GPU driver profile manifests |

| Setting | Default | Notes |
|---|---|---|
| Explore mode GPU acceleration | Enabled | Disable if the certified driver is not installed; falls back to CPU |
| Update channel | Production | Can be set to Early Access for pre-release builds |
| Telemetry and usage reporting | Enabled | Toggle in Preferences, Privacy; requires restart |
| Log verbosity | Info | Raise to Debug or Trace when opening support tickets |
| Auto-save interval | 10 minutes | Applies to unsaved Explore-mode studies |
| Scratch directory | `%LOCALAPPDATA%\Ansys\Discovery 2026\Cache` | Point to a fast SSD with 50 GB+ free |
| License server host | None | Set in Ansys Licensing Settings before first launch |

## Mode Comparison

| Mode | Solver engine | Approx. solve time (typical study) | GPU required | Best for |
|---|---|---|---|---|
| Explore | GPU-accelerated live solver | Seconds to low minutes | Yes, for full speed | Early trade studies and what-if geometry changes |
| Refine | Ansys high-fidelity solver | Minutes to hours | Optional | Final validation before handing to Mechanical or Fluent |
| Geometry only | None | Instant | No | CAD cleanup, model prep, and space claim work |
| Parametric sweep | Explore solver, batched | Scales with design points | Yes | Comparing design variants in a study table |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Pull geometry face | `P` |
| Move geometry | `M` |
| Blend or round edge | `B` |
| Measure distance | `D` |
| Toggle Explore and Refine mode | `Ctrl+Shift+E` |
| Run or update study | `F5` |
| Cancel running solve | `Esc` |
| Toggle selection filter | `S` |
| Fit view to model | `F` |
| Open Preferences | `Ctrl+,` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--file` | `<path.dsco>` | Opens a Discovery document on launch |
| `--mode` | `explore` or `refine` | Starts the session in the specified mode |
| `--gpu` | `on` or `off` | Forces GPU solver acceleration on or off |
| `--license-server` | `<host:port>` | Overrides the configured license server for this session |
| `--scratch` | `<directory>` | Sets the scratch and cache directory |
| `--log-level` | `info`, `debug`, `trace` | Sets session log verbosity |
| `--no-telemetry` | none | Disables usage reporting for this session |
| `--batch` | `<script.py>` | Runs a Python study script and exits |

```bash
Discovery2026.exe --file "C:\Projects\bracket.dsco" --mode explore --gpu on --log-level debug
```

| Exit Code | Meaning |
|---|---|
| 0 | Session ended normally |
| 1 | Unspecified application error |
| 2 | Invalid command-line argument |
| 3 | License checkout failed |
| 4 | GPU driver or acceleration initialization failed |

## Troubleshooting

### Explore Mode Falls Back to CPU

Results update slowly and the status bar reports CPU solve. This happens when the certified GPU driver is missing or a consumer card is detected.

1. Confirm the GPU is a certified professional card in the Ansys platform support matrix.
2. Install the current HPC or Studio driver from the GPU vendor, not the Game Ready driver.
3. Delete the shader cache under `%LOCALAPPDATA%\Ansys\Discovery 2026\Cache\`.
4. Relaunch with `--gpu on` and check the session log for driver version warnings.

### License Checkout Fails on Launch

The application opens but studies cannot run and an error cites the license server.

1. Open Ansys Licensing Settings and verify the server host and port.
2. Confirm the client machine can reach the server on TCP 1055 and 2325.
3. Check that a Discovery seat is available and not fully checked out by other users.
4. Test with `--license-server <host:port>` to rule out a stale local config.

### Large Assembly Runs Out of Memory

The session becomes sluggish or terminates during a sweep on a large model.

1. Raise the auto-save interval and save before running the study.
2. Close unused studies and release Refine-mode results to free RAM.
3. Move the scratch directory to an SSD with at least 50 GB free.
4. Reduce design points in the parametric sweep and re-run incrementally.

### CAD Import Shows Missing or Faceted Bodies

Imported parts appear simplified or a body is absent after opening.

1. Confirm the required Ansys CAD reader for that format is installed.
2. Re-export the source file from the CAD tool at the latest service pack.
3. Use Geometry only mode to inspect and repair the imported body.
4. Check the log under `%LOCALAPPDATA%\Ansys\Discovery 2026\Logs\` for reader errors.

## FAQ

### How does Discovery 2026 relate to Ansys Mechanical and Fluent?

Discovery 2026 shares geometry and study data with Mechanical and Fluent, so a Refine-mode model can be handed to the high-fidelity solvers. Teams often use Discovery for early screening and Mechanical or Fluent for final validation.

### Does the Explore-mode solver produce final validated results?

Explore mode produces fast, interactive results suitable for design direction and comparison, not sign-off. Refine mode runs the high-fidelity Ansys solver and is the correct path for validated analysis.

### Can Discovery 2026 run without a GPU?

The application launches and runs geometry work and Refine mode on CPU. Explore mode falls back to CPU but loses the interactive-speed benefit, and large studies may exceed practical solve times.

## Notes

Ansys, Discovery, Mechanical, Fluent, and SpaceClaim are trademarks of Ansys, Inc. or its subsidiaries. This page documents deployment and usage details for Ansys Discovery 2026 on Windows 10 and Windows 11 and is not affiliated with Ansys, Inc.