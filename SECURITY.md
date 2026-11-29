# Security Policy

WallpaperTONS ships as a compiled Windows application, so anyone who installs it
is trusting the maintainers and the release pipeline. This document explains how
to report a problem privately and what is considered in scope.

## Supported versions

| Version | Supported | Notes |
| :--- | :--- | :--- |
| **2.x** | ✅ Yes | Current release line. Security fixes land here. |
| 1.x | ❌ No | Superseded by 2.0.0. Please upgrade before reporting. |

Always test against the [latest release](https://github.com/Project-Tons/WallpaperTONS-App/releases/latest)
before reporting — the issue may already be fixed.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

1. Go to the **Security** tab of this repository.
2. Choose **Report a vulnerability** (GitHub private vulnerability reporting).
3. Include: affected version, Windows build (`winver`), WebView2 runtime version,
   reproduction steps, and the impact you believe the issue has.

If private reporting is unavailable, open a normal issue that contains **no
technical details** and ask a maintainer to open a private channel. Do not include
payloads, proof-of-concept code, or affected paths in a public thread.

### What to expect

- **Acknowledgement** within 7 days.
- An assessment and a remediation plan within 30 days.
- Credit in the release notes once a fix ships, unless you ask to stay anonymous.

This is a free, volunteer-maintained project. These are targets, not a contractual SLA.

## Scope

In scope:

- Taskbar / DWM manipulation (privilege handling, restoring system state after a crash or kill).
- Command execution or argument injection through the bundled SteamCMD workflow.
- Path traversal, unsafe extraction, or symlink handling when importing local media or extracting Workshop downloads.
- Memory-safety and resource-exhaustion issues in the host↔WebView2 bridge (IPC surface, message validation).
- Insecure update or download behaviour, missing checksum validation, or a release asset whose published hash does not match.
- Any network traffic the app initiates that is not listed in [PRIVACY.md](./PRIVACY.md).

Out of scope:

- Issues that require an attacker to already have administrator or physical access.
- Cosmetic bugs, crashes without a security impact (use the bug report template instead).
- Third-party components themselves (WebView2, ONNX Runtime, SteamCMD) — report those upstream, but tell us if WallpaperTONS is affected.
- The SmartScreen warning caused by the binaries not yet being Authenticode-signed. This is a known limitation, tracked below.

## Known limitations

- **Binaries are not Authenticode-signed yet**, so Windows SmartScreen will warn on
  first run. Verify your download against the `SHA256SUMS.txt` asset attached to
  each release (or the checksum in the release notes) before running it.
- **The v2.0.0 archive was originally published encrypted.** It was replaced on
  2026-11-28 with an unencrypted package, so current downloads scan normally. If a
  download still asks for a password it is an older copy: fetch the file again from the
  release page and compare it with `SHA256SUMS.txt`.

## Verifying a release

```powershell
# In PowerShell, from the folder containing the downloaded file:
Get-FileHash .\WallpaperTONS-App-v2.0.0.rar -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` on the release page. If it does not match,
delete the file and do not run it. Report the mismatch through the private channel above.
