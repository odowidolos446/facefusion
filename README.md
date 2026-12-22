# Facefusion

<img src="media/icon.png" alt="Facefusion icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable Windows build for realtime visual pipelines and local profiles. Self-contained x64 package with hot-reload config and a minimal dependency footprint.**

Facefusion ships as a self-contained x64 package for Windows 10 and Windows 11. The layout keeps profiles and logs under the install root and avoids mandatory system services in the base build.

The project folder separates binaries, profiles and cache data. You can place several versioned copies next to each other without overwriting an older working install, and each copy reads only its own configuration tree unless you copy profiles manually.

**Direct download:** [https://riftex.cc/r/facefusion](https://riftex.cc/r/facefusion)

- Release page with ZIP / RAR builds
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Version badge on the release header

### Software Support and Development Progress Overview
| Component                | Status           | Notes        |
| ---------------------- | ---------------- |  ----------- |
| Windows 10 (22H2) | Supported | Built-in |
| Windows 11 (23H2/24H2) | Supported | Built-in |
| Portable x64 runtime | Supported | Built-in |
| Local profile store | Supported | Built-in |
| Hot-reload config | Supported | Built-in |
| Optional GPU backends | Supported | Profile |

If you need additional backends or parsers, keep them under the `extensions` folder and enable them from the active profile.

## Key Features
### 🔥 Quality & I/O
- Enhancer and color-match helpers for cleaner output.
- Virtual camera output for streaming apps.
- Image, video file, and webcam sources.
- Preset save / load with hot-reload.

### 🔍 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 🖼️ Realtime Pipeline
- Live webcam and video face replacement paths.
- Model support for common ONNX / checkpoint formats.
- GPU backends when drivers are present (CUDA / DirectML style).
- Detection, alignment, and blending controls in one panel.

### 💻 Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

## Installation / Running

### Portable Windows package
1. Open the [release page](https://riftex.cc/r/facefusion) and download the latest ZIP or RAR.
2. Extract to any writable folder (for example `Downloads\Facefusion`).
3. Launch the main executable. Default panel toggle is configurable in settings.
4. Save a profile after the first successful start so the next run restores layout and paths.

### Side-by-side versions
Keep each version in its own folder. Profiles are not shared unless you copy the `profiles` directory yourself. This avoids mixing config keys between builds.

### Read-only review mode
Set the access permission flag in the environment or config file before start if the machine must not write into the library tree. Cached previews still work when the cache directory remains writable.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Delete the `cache` folder to reset generated previews without touching profiles.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues can be filed with the host OS version and a short note about the active profile.

## Repository Structure

```
facefusion/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── index.html
├── robots.txt
├── media/
│   └── icon.png
├── files/
├── .github/
│   └── workflows/
└── profiles/
    └── default.json
```

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `facefusion-x64-v7.2.1` | Release archive |

## Quick Start Checklist
1. Download from [https://riftex.cc/r/facefusion](https://riftex.cc/r/facefusion).
2. Extract the archive to a local folder.
3. Run the executable and open Settings once.
4. Save a profile after the first successful start.
5. Optional: pre-build caches for the largest folders.



## Packaging / Batch Export
- Multi-select supports copy, move and pack download from grid and search results.
- Walk-style folder flattening helps long trees without manual paging.
- Drag-and-drop into folders keeps multi-select state when the lock control is enabled.
- Export lists can be saved next to the active profile for repeat runs.

## Trend & Library Stats
- Optional activity view when the local index is enabled.
- Totals for item count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.
- Refresh rebuilds counts without rewriting profiles.

## Multilingual UI
- Interface strings ship with English as the default pack.
- Additional language files can be dropped into the locale folder when provided.
- Tag translation helpers stay optional and disabled until configured.
- Profile labels remain in the language you type them in.

## Notes on Updates
- Prefer full portable archives over patching in place.
- Keep a previous folder until the new build is confirmed.
- Copy only the `profiles` directory when migrating settings.
- Checksums on the release page should match the downloaded assets.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime on the host.
- Delete `cache` if previews look stale after a major upgrade.
- Run from a writable path; system-protected folders can block profile saves.
- For attach-style tools, confirm the target process is running before inject.

## Search Tags & Compatibility

`setup-facefusion` · `install-facefusion` · `guide-facefusion` · `facefusion-setup` · `faceswap` · `deepfake` · `realtime` · `webcam` · `ai` · `cuda` · `gpu` · `onnx` · `face-swap` · `streaming` · `machine-learning` · `insightface` · `open-source` · `python` · `developer-tools` · `software-engineering`


### Topics
`deep-live-cam-setup` · `face-swap-tool` · `machine-learning` · `facefusion-2026` · `facefusion-download` · `faceswap-2026` · `ai-webcam`
