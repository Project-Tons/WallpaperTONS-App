# Maintaining WallpaperTONS

A short, repeatable checklist so a release never depends on remembering what happened
last time. Written for a single maintainer who ships compiled Windows builds.

## One-time repository setup

- [x] `LICENSE` (Apache-2.0) and `NOTICE` present.
- [x] `SECURITY.md`, `PRIVACY.md`, `CONTRIBUTING.md`, `CHANGELOG.md` present.
- [x] Private vulnerability reporting enabled: **Settings → Code security**.
- [x] Labels exist: `bug`, `enhancement`, `needs-triage`.
- [ ] Code signing available (see *Signing* below — optional but it removes the
      SmartScreen warning for every user).

## Release checklist

### 1. Prepare

1. Move the **Unreleased** section of `CHANGELOG.md` into a new `## [x.y.z] — YYYY-MM-DD`
   section, leaving a fresh empty `Unreleased` at the top.
2. Bump the version in the application and in any installer metadata.
3. Build the artifacts you intend to ship.

### 2. Package (Windows)

1. Delete the `SteamCMD` folder from the build output. **Never ship SteamCMD** — Valve's
   licence does not permit redistribution; the app downloads it on first use.
2. Right-click the application folder → **7-Zip → Add to archive**.
3. Choose `zip`, set the name to `WallpaperTONS-vX.Y.Z.zip`.
4. **Leave the password field empty.** Encrypted archives defeat antivirus scanning and
   break the normal download-and-run flow. This is not optional.

### 3. Test before publishing

Run the extracted build on a clean Windows machine or a second user account and confirm:

- [ ] The window opens (WebView2 runtime present).
- [ ] A static and a live wallpaper apply correctly.
- [ ] Multi-monitor apply / duplicate / stretch works.
- [ ] Taskbar: each visual state applies, and **Normal** restores the original look.
- [ ] Killing the process with Task Manager leaves a documented recovery path
      (restart `explorer.exe`).
- [ ] Uninstall leaves no surprise: settings folder removed, startup entry removed.

### 4. Checksums

```powershell
.\scripts\New-Checksums.ps1 -Path .\dist
.\scripts\New-Checksums.ps1 -Path .\dist -Verify
```

The first command writes `dist\SHA256SUMS.txt`; the second proves it matches.

### 5. Publish the release

1. **Releases → Draft a new release**, tag `vX.Y.Z`, title `WallpaperTONS vX.Y.Z`.
2. Attach the `.zip` and the generated `SHA256SUMS.txt`.
3. Paste the hash of the main asset into the release notes (users read the notes first).
4. State the requirements and the SmartScreen warning every time.
5. Publish.

### 6. Verify after publishing

- [ ] `Release checksums` workflow ran and attached its own `SHA256SUMS.txt`
      (it overwrites the manual one with the same content — both are correct).
- [ ] `Docs check` is green on `main`.
- [ ] The published hash equals the hash of the file you uploaded. If you re-upload or
      replace an asset **after** publishing checksums, you must regenerate them:
      delete the old `SHA256SUMS.txt` asset and push any commit, or run
      `Backfill release checksums` manually.

## Signing

Not signing is acceptable while the project is small; the checksums are the mitigation.
When ready, two free-ish routes:

- **SignPath Foundation** — free code signing for open-source projects (application required).
- **Azure Trusted Signing** — paid, low monthly cost, integrates with GitHub Actions.

Then sign every `.exe`/`.dll` before packaging:

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /a WallpaperTONS.exe
```

## Things that bit us before

| Incident | Lesson |
| :--- | :--- |
| A password-protected `.rar` was the only artifact | Ship plain `.zip`; encrypted archives look like malware to users and to scanners. |
| SteamCMD was bundled in the archive | Never redistribute it; download on first use. |
| The release-notes link pointed at a `desktop` branch that never existed | Link to tags or files that exist, or to `CHANGELOG.md`. |
| A Dropbox `/t/` link was used for the wallpaper pack | Temporary links expire; use release assets. |
| A release asset was replaced after the checksum was published | Recompute and republish checksums in the same action. |
| Re-uploading an asset reset its download counter from 23 to 1 | Replacing a file on an existing release destroys its download count and its date, which makes the project look unused. Publish a **new patch release** (`v2.0.1`) instead of overwriting assets. |
| CI failed with *"account is locked due to a billing issue"* for a day | Check **Settings → Billing** before debugging workflows; the job never even starts. |
