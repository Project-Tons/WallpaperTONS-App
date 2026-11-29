# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Distribution format:** the v2.0.0 archive was rebuilt **without a password** and
  re-uploaded, so its SHA-256 changed; the release notes now carry the current hash.
  Future releases ship as a plain `.zip` archive or a signed installer, because
  encrypted archives defeat automated scanning and make the normal download-and-run
  flow impossible (see [SECURITY.md](./SECURITY.md#known-limitations)).
- **SteamCMD:** will be downloaded from Valve on first use of the Smart Store rather
  than bundled in the release archive (see [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md#steamcmd--important)).

### Added

- Release workflow that publishes a `SHA256SUMS.txt` asset with every release.
- `Backfill release checksums` workflow: attaches `SHA256SUMS.txt` to releases that
  predate the workflow, and repairs a release whose asset was replaced.
- `scripts/New-Checksums.ps1` — generates or verifies `SHA256SUMS.txt` locally, so
  publishing checksums never depends on CI being available.
- [`docs/MAINTAINING.md`](./docs/MAINTAINING.md) — a release checklist covering packaging
  without a password, testing before publishing, checksums, and the incidents to avoid.
- Repository licence ([Apache-2.0](./LICENSE)) with a [NOTICE](./NOTICE) file, plus [SECURITY.md](./SECURITY.md),
  [PRIVACY.md](./PRIVACY.md), [CONTRIBUTING.md](./CONTRIBUTING.md), and
  [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).
- Issue templates, a pull request template, and a documentation check workflow.

### Fixed

- README no longer claims the application works "entirely offline" with "no network
  access"; the offline scope and the three networked features are now stated explicitly.
- README documents the requirements that v2 actually has (disk space, DirectML GPU,
  possible elevation) instead of the v1 list.
- Installation steps no longer contradict the release notes about portable vs. installed setup.
- Removed the stray 1-byte `assets/screenshots/By Jiro` file.
- Screenshot assets recompressed: 1028 KB → 598 KB (−42%) with no visible quality loss.

## [2.0.0] — 2026-10-15

The compiled x64 release. Distribution: `WallpaperTONS-App-v2.0.0.rar`.

### Added

- **Steam Workshop Smart Store** — browse, search, and download animated community
  wallpapers in-app. Downloads land in `%APPDATA%\WallpaperTONS\Live_WallpaperTONS`.
- **AI super-resolution** — Real-ESRGAN 4× upscaling of static wallpapers on demand,
  accelerated through DirectML and ONNX Runtime.
- **Multi-monitor support** — apply a wallpaper per display, duplicate it across all
  displays, or stretch one image across the desktop.
- **Game detection and performance guard** — rendering pauses automatically when a game
  or 3D full-screen application is detected.
- Settings split into General, Appearance, Taskbar, Automation & Gaming, and Storage & Folders.

### Changed

- Taskbar visual states now cover Transparent, Blur, Acrylic, and Normal, including
  Windows 11 24H2 XAML island taskbars.
- Profile avatar and badges sync from GitHub.

### Fixed

- Startup flicker and duplicated loading on launch.
- Rounded window corners and glassmorphism rendering artefacts.

## [1.0.0] — 2026-06-24

First public release. Distribution: `WallpaperTONS_Setup.exe` (installer).

### Added

- Static and live wallpaper rendering through Microsoft Edge WebView2.
- Taskbar transparency, blur, and acrylic effects via the Windows Desktop Window Manager.
- Local media library with no network dependency for core features.

---

[Unreleased]: https://github.com/Project-Tons/WallpaperTONS-App/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/Project-Tons/WallpaperTONS-App/releases/tag/v2.0.0
[1.0.0]: https://github.com/Project-Tons/WallpaperTONS-App/releases/tag/v1.0.0
