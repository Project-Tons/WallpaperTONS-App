<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/logo-dark.svg">
  <img src="./assets/logo.svg" width="110" alt="WallpaperTONS Logo">
</picture>

<h1 align="center">WallpaperTONS</h1>

<b>Desktop Environment &amp; Taskbar Utility for Windows</b>
<br>
<i>A free C#/WPF utility for rendering static and live wallpapers and managing taskbar visual states.</i>

<br><br>

<a href="https://github.com/Project-Tons/WallpaperTONS-App/releases/latest"><img src="./assets/download.svg" width="260" alt="Download Latest Release"></a>

<br><br>

<img src="https://img.shields.io/badge/Platform-Windows_10_%7C_11-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Platform">
<img src="https://img.shields.io/badge/Architecture-x64-24292f?style=flat-square" alt="Architecture">
<img src="https://img.shields.io/badge/Rendering-WebView2-2ea44f?style=flat-square" alt="Rendering">
<img src="https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square" alt="Apache License 2.0">
<img src="https://img.shields.io/github/v/release/Project-Tons/WallpaperTONS-App?style=flat-square&label=Latest" alt="Latest release">

<sub><a href="#highlights">Highlights</a> &nbsp;·&nbsp; <a href="#features">Features</a> &nbsp;·&nbsp; <a href="#requirements">Requirements</a> &nbsp;·&nbsp; <a href="#installation">Installation</a> &nbsp;·&nbsp; <a href="#verify-your-download">Verify Download</a> &nbsp;·&nbsp; <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;·&nbsp; <a href="#license">License</a></sub>

<br>

<sub><b>Free</b> &nbsp;·&nbsp; <b>No account</b> &nbsp;·&nbsp; <b>No telemetry</b> &nbsp;·&nbsp; <b>No install — extract and run</b> &nbsp;·&nbsp; <b>Apache-2.0</b></sub>

<br>

<sub>⭐ If WallpaperTONS is useful to you, <a href="https://github.com/Project-Tons/WallpaperTONS-App/stargazers">a star</a> helps other people find it.</sub>

<br><br>

<img src="./assets/hero.svg" width="100%" alt="WallpaperTONS application preview: static and live wallpapers, taskbar states">

</div>

<br>

> **Overview:** WallpaperTONS renders local images and video as desktop backgrounds through Microsoft Edge WebView2, and configures taskbar transparency, blur, and acrylic effects through the Windows Desktop Window Manager (DWM). Wallpapers, multi-monitor handling, and taskbar styling work entirely on your machine. Only the optional Smart Store and the creator profile card use the network — see [Privacy](#privacy).

## Highlights

Everything new since the first public release:

| | |
| :--- | :--- |
| **Steam Workshop Smart Store** | Browse, search, and download animated community wallpapers from inside the app, with live discovery, your library, and popularity sorting. Downloads are stored locally in `%APPDATA%\WallpaperTONS`. |
| **AI super-resolution** | Real-ESRGAN 4× upscaling of static wallpapers on demand, accelerated with DirectML and ONNX Runtime. Toggle it under *Settings → General → AI Image Enhancement*. |
| **Multi-monitor support** | Apply a wallpaper per display, duplicate it across all displays, or stretch a single image across the whole desktop. |
| **Game detection** | Live rendering pauses automatically when a game or 3D full-screen application is detected, freeing GPU and CPU while you play. |
| **Reworked taskbar states** | Transparent, Blur, Acrylic, and Normal, including Windows 11 24H2 XAML island taskbars, with automatic restore of your original appearance on exit. |
| **Content controls** | Optional automatic blurring of sensitive (NSFW) imagery across wallpaper cards. |

## Features

<table>
<tr>
<td width="50%" valign="top"><img src="./assets/icon-taskbar.svg" width="48" alt=""><br><b>Taskbar Customization</b><br><sub>Interfaces with Windows DWM to apply Acrylic, Blur, or Transparent visual states to the system taskbar, and restores the original state when the app exits.</sub></td>
<td width="50%" valign="top"><img src="./assets/icon-webview.svg" width="48" alt=""><br><b>WebView2 Rendering</b><br><sub>Uses the Edge WebView2 runtime to render local video and image files efficiently, with hardware acceleration.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="./assets/icon-media.svg" width="48" alt=""><br><b>Local Media Library</b><br><sub>Manages high-resolution images and video stored on your own disks, with cropping and AI enhancement before applying.</sub></td>
<td width="50%" valign="top"><img src="./assets/icon-offline.svg" width="48" alt=""><br><b>Offline-First Core</b><br><sub>Wallpapers, multi-monitor setup, and taskbar styling need no connection and send no telemetry. The Smart Store and profile sync are optional and clearly listed in the privacy policy.</sub></td>
</tr>
</table>

Also included: per-display wallpaper assignment, game detection and rendering pause, startup automation (*Run on Windows Startup*), sidebar auto-hide lock, sensitive-content blurring, and a five-tab settings panel (General, Appearance, Taskbar, Automation &amp; Gaming, Storage &amp; Folders).

## Requirements

| Specification | Requirement |
| :--- | :--- |
| **Operating System** | Windows 10 (Build 19041 or newer) or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Runtime** | Microsoft Edge WebView2 Runtime (bundled with Windows 11; install it on Windows 10) |
| **Graphics** | DirectX 12 capable GPU. A DirectML-capable GPU is strongly recommended for *AI Image Enhancement* |
| **Memory** | 4 GB or more; 8 GB recommended when using 4K video wallpapers or AI upscaling |
| **Disk space** | About 1 GB free is recommended: the application, the Workshop download engine, AI model files, and any wallpapers you keep |
| **Permissions** | Wallpapers run as a standard user. Taskbar customization may require administrator rights depending on your system policy |

## Installation

### Recommended: v2.0.0 (portable)

1. Download **`WallpaperTONS-App-v2.0.0.rar`** from the [latest release](https://github.com/Project-Tons/WallpaperTONS-App/releases/latest).
2. Verify the file — see [Verify your download](#verify-your-download).
3. Extract the archive to a folder you can write to, for example `C:\Users\<you>\Apps\WallpaperTONS`. Avoid `C:\Program Files`, which needs elevation for the app's own data.
4. Run `WallpaperTONS.exe`.
5. Pick a wallpaper, then configure taskbar styling and optional features in Settings.

> **No password, no encryption:** the v2.0.0 archive extracts directly. It used to be encrypted, which blocked automated scanning by GitHub and antivirus products; that package was replaced with a plain one. If your extraction tool asks for a password, you are opening an older download — get the file again from the [release page](https://github.com/Project-Tons/WallpaperTONS-App/releases/latest) and check its SHA-256.
>
> **SmartScreen:** the binaries are not Authenticode-signed yet, so Windows will show *"Windows protected your PC"* on first run. Confirm the SHA-256 hash matches the release before choosing *More info → Run anyway*.

### Legacy: v1.0.0 (installer)

`WallpaperTONS_Setup.exe` is kept for reference only. It is **superseded and unsupported**: it has no Smart Store, no AI upscaling, no multi-monitor support, and will not receive security fixes. Install v2.0.0 instead.

### Uninstall and clean up

1. Open **Settings → Taskbar** and turn off *Enable Custom Taskbar* so your original taskbar state is restored.
2. Quit WallpaperTONS.
3. Delete the folder you extracted it to.
4. Delete `%APPDATA%\WallpaperTONS` to remove settings and downloaded wallpapers.
5. If you enabled *Run on Windows Startup*, remove the leftover entry in Task Manager → Startup apps.

## Verify your download

Every release publishes its SHA-256 checksums. Newer releases also attach a `SHA256SUMS.txt` file; for older releases the hash is in the release notes.

```powershell
# PowerShell, in the folder containing the downloaded file
Get-FileHash .\WallpaperTONS-App-v2.0.0.rar -Algorithm SHA256 | Format-List
```

Compare the `Hash` value character by character with the checksum published on the release page. If it does not match, delete the file and do not run it — then report it through [SECURITY.md](./SECURITY.md).

Prefer a tool that is already installed?

```powershell
# Windows, built in — no PowerShell module needed
certutil -hashfile .\WallpaperTONS-App-v2.0.0.rar SHA256
```

```bash
# Linux, macOS or WSL, run next to the download and SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

If you cloned this repository, the bundled helper reads the checksum file and reports every mismatch at once:

```powershell
.\scripts\New-Checksums.ps1 -Path .\downloads -Verify
```

## Privacy

WallpaperTONS has no accounts, no analytics, no advertising SDKs, and no crash reporting. Network access is limited to three optional, documented features:

| Feature | Destination | When |
| :--- | :--- | :--- |
| Smart Store / Workshop downloads | Valve Steam servers | Only while you browse or download |
| Creator profile card | `api.github.com` | On launch and when the About panel opens |
| Website link | `project-tons.free.nf` | Only if you click it |

Settings and downloaded wallpapers stay in `%APPDATA%\WallpaperTONS`. The full policy is in [PRIVACY.md](./PRIVACY.md).

## Screenshots

<div align="center">

<img src="./assets/screenshots/01.jpg" alt="Browse wallpapers" width="1100"><br><sub><b>Browse wallpapers</b></sub>

<br>

<table>
<tr><td width="50%" align="center"><img src="./assets/screenshots/02.jpg" width="900" alt="Details and cropping"><br><sub><b>Details &amp; crop</b></sub></td><td width="50%" align="center"><img src="./assets/screenshots/03.jpg" width="900" alt="Online favorites"><br><sub><b>Online favorites</b></sub></td></tr>
<tr><td width="50%" align="center"><img src="./assets/screenshots/04.jpg" width="900" alt="Smart Store browsing Steam Workshop wallpapers"><br><sub><b>Smart Store — Steam Workshop</b></sub></td><td width="50%" align="center"><img src="./assets/screenshots/05.jpg" width="900" alt="Downloads and history"><br><sub><b>Downloads &amp; history</b></sub></td></tr>
<tr><td width="50%" align="center"><img src="./assets/screenshots/06.jpg" width="900" alt="My live wallpapers"><br><sub><b>My live wallpapers</b></sub></td><td width="50%" align="center"><img src="./assets/screenshots/07.jpg" width="900" alt="Settings — General, including AI Image Enhancement"><br><sub><b>Settings — General</b></sub></td></tr>
<tr><td width="50%" align="center"><img src="./assets/screenshots/08.jpg" width="900" alt="Settings — Appearance"><br><sub><b>Settings — Appearance</b></sub></td><td width="50%" align="center"><img src="./assets/screenshots/09.jpg" width="900" alt="Settings — Taskbar visual effects"><br><sub><b>Settings — Taskbar</b></sub></td></tr>
<tr><td width="50%" align="center"><img src="./assets/screenshots/10.jpg" width="900" alt="Manage live wallpapers"><br><sub><b>Manage live wallpapers</b></sub></td><td width="50%" align="center"><img src="./assets/screenshots/11.jpg" width="900" alt="About the creator"><br><sub><b>About the creator</b></sub></td></tr>
</table>

</div>

## Troubleshooting

**The app does not start, or the window stays blank.**
The WebView2 runtime is missing. Install the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and launch the app again. Windows 11 normally includes it.

**Windows says "Windows protected your PC".**
Expected until the binaries are Authenticode-signed. Check the hash from [Verify your download](#verify-your-download); only continue if it matches.

**Extraction asks for a password.**
The current archive is not encrypted, so you are opening an older download. Get the file again from the [release page](https://github.com/Project-Tons/WallpaperTONS-App/releases/latest) and verify its SHA-256 against `SHA256SUMS.txt`.

**My taskbar stayed transparent/blurred after a crash.**
The automatic restore runs on a clean exit, so a force-kill or power loss can leave the taskbar modified. Open Task Manager, find **Windows Explorer**, and choose **Restart**. You can also re-apply a state and switch back to *Normal* in Settings → Taskbar.

**The Smart Store shows no results or downloads fail.**
Steam servers must be reachable on your network; proxies, VPNs, and restrictive firewalls can block them. Confirm you have at least ~500 MB free on the drive that holds `%APPDATA%`, then retry.

**AI Image Enhancement is very slow.**
Upscaling runs on the GPU through DirectML. On integrated graphics a 4K image can take a while; treat it as a one-time operation on static wallpapers and leave it off for live wallpapers.

**A wallpaper only appears on one display.**
Open the monitor selector, re-read the current display arrangement, then apply per display, duplicate, or stretch. Re-apply after changing your monitor layout in Windows.

**Wallpapers keep rendering while I game.**
Enable game detection under Settings → Automation &amp; Gaming. If a specific title is not detected, please open a bug report with the executable name.

**Where are my settings and wallpapers?**
`%APPDATA%\WallpaperTONS`. Delete that folder to reset the app to a clean state.

**Still stuck?** Open a [bug report](https://github.com/Project-Tons/WallpaperTONS-App/issues/new/choose) with your version, Windows build, and GPU. Security problems go through [SECURITY.md](./SECURITY.md) instead — never a public issue.

## Contributing

Contributions to documentation, assets, issue triage, and code are welcome. Start with [CONTRIBUTING.md](./CONTRIBUTING.md), follow the issue and pull request templates, and check the [changelog](./CHANGELOG.md) before submitting a user-visible change.

This project is not affiliated with Valve, Steam, or Wallpaper Engine. Workshop wallpapers remain the property of their creators — see [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).

## License

Released under the [Apache License 2.0](./LICENSE). You may use, modify, and redistribute this project, including commercially, provided you keep the copyright and attribution notices, state significant changes, and ship a copy of the licence together with the [NOTICE](./NOTICE) file.

The licence also carries an express patent grant from every contributor and a trademark restriction, so it is a stronger guarantee than a plain permissive licence.

<sub>Third-party components and Workshop content are covered in [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).</sub>

<br>

<div align="center">

<img src="./assets/divider.svg" width="60%" alt="">

<sub>WallpaperTONS &nbsp;·&nbsp; Project-Tons</sub>

<sub>&copy; 2026 Project-Tons &nbsp;·&nbsp; Apache-2.0 licensed</sub>

</div>
