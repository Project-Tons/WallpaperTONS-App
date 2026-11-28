# Third-Party Notices

WallpaperTONS is not affiliated with, endorsed by, or sponsored by Valve Corporation,
Steam, Microsoft, or Wallpaper Engine. All trademarks belong to their respective owners.

This file lists the third-party components and content the application interacts with,
and the obligations that come with each one.

## Runtime dependencies

| Component | Owner | Licence / terms | How it is used |
| :--- | :--- | :--- | :--- |
| **Microsoft Edge WebView2 Runtime** | Microsoft | Microsoft distributable code terms | Renders HTML/JS wallpaper content. A prerequisite: it is **not** bundled, it is installed once per machine by Microsoft. |
| **.NET / WPF** | Microsoft | MIT | Application framework. |
| **ONNX Runtime** | Microsoft | MIT | Inference engine for the AI upscaling feature. |
| **DirectML** | Microsoft | Microsoft terms | GPU acceleration for inference on Windows. |
| **Real-ESRGAN** (4× model) | Xintao Wang et al. | BSD-3-Clause | Super-resolution model weights used by *AI Image Enhancement*. |

## SteamCMD — important

WallpaperTONS v2.0.0 ships with SteamCMD **pre-bundled** in the archive. That is a
licensing problem, not a technical preference: Valve's SteamCMD licence does not grant
redistribution rights, and Valve expects each user to obtain SteamCMD from Valve.

The intended model, and what future releases must do:

1. Ask the user to confirm the download on first use of the Smart Store.
2. Download SteamCMD directly from Valve's official URL into the app's own data folder.
3. Never re-host, mirror, or bundle SteamCMD inside a release asset.

Until that change ships, the bundled copy remains in v2.0.0 only; it is removed in the
next release. See [CHANGELOG.md](./CHANGELOG.md).

## Steam Workshop content

The Smart Store browses and downloads animated wallpapers published on Steam Workshop.
That content is created and owned by third-party authors, not by this project:

- WallpaperTONS does not claim ownership of, relicense, or redistribute Workshop content.
- Downloads happen only on your explicit request, for your personal use.
- Each item remains subject to its creator's terms and Valve's Steam Subscriber Agreement.
- If you are a creator and want an item excluded from in-app discovery, open an issue and
  it will be removed from the curated index.

## Content shown in screenshots

The screenshots in `assets/screenshots/` display Workshop wallpapers and other
third-party artwork purely to illustrate the interface. Copyright in that artwork stays
with its owners; it is reproduced here as part of product documentation.

## Assets in this repository

Logos, icons, and documentation images under `assets/` are part of this project and are
covered by the repository licence ([Apache-2.0](./LICENSE)).
