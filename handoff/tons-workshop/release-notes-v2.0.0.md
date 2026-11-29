### T.O.N.S Asset Retriever v2.0 — Installer Release

> **Superseded.** [v3.0.0](https://github.com/Project-Tons/T.O.N.S_Workshop/releases/tag/v3.0.0) is the current release. This page is kept for reference only and receives no fixes.

This release switches distribution from a portable archive to a Windows installer (x64). The retrieval engine is the same one that shipped in v1.0.0.

**Release highlights**

* **Installer-based distribution** — setup registers the application with the Start menu and with *Apps & features*, so uninstalling no longer means deleting a folder by hand.
* **Direct media retrieval** from public URLs: paste a link, choose a destination, download the file.
* **No account and no telemetry** — nothing is sent anywhere except the requests for the links you supply.
* **x64 build**, no runtime to install separately.

**Installation**

1. Download **`TONS_Asset_Retriever_Setup.exe`** from the assets below.
2. Verify the SHA-256 against the value published further down this page — see *Verifying your download*.
3. Run the installer and follow the wizard.
4. Launch the application from the Start menu.

> The binary is not Authenticode-signed yet, so Windows SmartScreen may show *"Windows protected your PC"*. Verify the checksum first; only continue with *More info → Run anyway* if it matches.

**Uninstalling**

*Windows Settings → Apps → Installed apps → T.O.N.S Asset Retriever → Uninstall*. Files you downloaded are not removed by the uninstaller.

**Verifying your download**

```powershell
Get-FileHash .\TONS_Asset_Retriever_Setup.exe -Algorithm SHA256
```

**SHA-256 Checksum (`TONS_Asset_Retriever_Setup.exe`):**
`6e779b55c838eab493723d7003802d2f1970cff47b9b32f69029eb67f6867a7a`

**Full Changelog**: https://github.com/Project-Tons/T.O.N.S_Workshop/compare/v1.0.0...v2.0.0

**Responsible use:** this is a download client. It does not host or index content. Download only material you have the right to use, and respect the terms of the site you retrieve from.

<div align="center">
  <h3>• Application Screenshots •</h3>
  <br>
  <img src="https://i.imgur.com/FYp8wjA.png?fb" alt="Main Interface" width="100%">
  <br><br>
  <img src="https://i.imgur.com/5b3cqog.png?fb" alt="Downloading State" width="100%">
  <br><br>
  <img src="https://i.imgur.com/ZosmDuk.png?fb" alt="Finished Output" width="100%">
  <br><br>
  <img src="https://i.imgur.com/a9MeWcf.png?fb" alt="Finished Output" width="100%">
  <br><br>
  <img src="https://i.imgur.com/9aR0UvS.png?fb" alt="Finished Output" width="100%">
  <br><br>
</div>
