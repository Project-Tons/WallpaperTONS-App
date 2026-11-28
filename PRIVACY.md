# Privacy Policy

WallpaperTONS is a local desktop utility. It has no user accounts, no analytics, no
advertising SDKs, and no crash-reporting backend. The core features — static and live
wallpapers, multi-monitor handling, and taskbar visual states — work with no internet
connection at all.

Three optional features do use the network. They are listed below in full.

## Network access

| Feature | Destination | What is sent | When |
| :--- | :--- | :--- | :--- |
| **Smart Store / Steam Workshop** | Valve Steam servers (via SteamCMD) | The search term or Workshop item ID you requested, plus your public IP as part of the normal TLS connection | Only while you browse or download from the Store |
| **Creator profile sync** | `api.github.com` (GitHub REST API) | No personal data — an anonymous request for the maintainer's public profile, to display the avatar and badges | On startup, when the About panel is opened |
| **Website link** | `project-tons.free.nf` | Nothing — this is a plain link that only opens when you click it | Only when clicked |

No other endpoints are contacted. If you observe traffic to any host that is not in
this table, treat it as a security issue and report it privately per
[SECURITY.md](./SECURITY.md).

There is **no telemetry**: no usage statistics, no feature counters, no device
fingerprinting, no crash uploads.

## Data stored on your computer

Everything the app keeps stays on your machine:

| Path | Contents |
| :--- | :--- |
| `%APPDATA%\WallpaperTONS\` | Application settings, downloaded wallpapers (including `Live_WallpaperTONS`), and cached Store metadata |
| Windows Startup | An entry is created **only** if you enable *Run on Windows Startup* in Settings |

Nothing in these folders is uploaded anywhere.

## Removing your data

1. Turn off *Enable Custom Taskbar* in Settings so your original taskbar state is restored.
2. Quit the app and delete the folder you extracted it to.
3. Delete `%APPDATA%\WallpaperTONS` to remove downloaded wallpapers and settings.

## Third parties

- **Valve / Steam** — when you use the Smart Store, Valve's servers process the request
  under the [Steam Privacy Policy](https://store.steampowered.com/privacy_agreement/).
  Workshop wallpapers remain the property of their creators; see
  [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).
- **GitHub** — profile lookups go through GitHub's public API under the
  [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement).

## Changes to this policy

Material changes to what the app transmits will be documented in
[CHANGELOG.md](./CHANGELOG.md) and in the release notes for the version that
introduces them.
