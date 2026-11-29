### T.O.N.S Asset Retriever v3.0 — The "Smart Store" Update

This is the current release of **T.O.N.S Asset Retriever** (x64). The application is distributed as a portable archive: extract it and run, with no installer and no registry changes.

**Release highlights**

* **In-app Store integration** — browse, search and preview items in the built-in Store tab and add them to the queue with one click, without opening a browser.
* **Fluent UI/UX** — Windows 11 styling, micro-animations, glassmorphism overlays and gradient effects.
* **Smart Queue Guard (auto-start)** — links added while a batch is running join the active queue and start automatically.
* **Real-time progress** — every card shows a live progress bar with downloaded MB, total size, current speed and a time-remaining estimate.
* **Pause / resume engine** — pause the whole batch or a single item, and clear idle jobs without interrupting active downloads.
* **History & Library** — a dedicated Library tab keeps track of everything you have already retrieved.

**Installation**

1. Download **`T.O.N.S_Workshop.rar`** from the assets below.
2. Verify the SHA-256 against the value published further down this page — see *Verifying your download*.
3. Extract the archive to a folder you can write to, for example `C:\Users\<you>\Apps\TONS`.
4. Run the application. Use the Store tab to browse, or paste a media link and start downloading.

> The binaries are not Authenticode-signed yet, so Windows SmartScreen may show *"Windows protected your PC"*. Verify the checksum first; only continue with *More info → Run anyway* if it matches.

**Uninstalling:** quit the app and delete the folder you extracted it to. Downloaded files stay where you saved them.

**Verifying your download**

```powershell
Get-FileHash .\T.O.N.S_Workshop.rar -Algorithm SHA256
```

The same value is attached to this release as `SHA256SUMS.txt`, so it can also be checked with:

```bash
sha256sum -c SHA256SUMS.txt
```

**SHA-256 Checksum (`T.O.N.S_Workshop.rar`):**
`23190eb13793608b48af43c57f040f87281e0177980e2703ca4ff704a6c5c6d6`

**Full Changelog**: https://github.com/Project-Tons/T.O.N.S_Workshop/compare/v2.0.0...v3.0.0

**Responsible use:** this is a download client. It does not host or index content, and it is not affiliated with any site or platform you retrieve from. Download only material you have the right to use, and respect the rights of creators.

<div align="center">
  <h3>• Application Screenshots •</h3>
  <br>
  <img src="https://i.imgur.com/mmhJUkD.png?fb" alt="The New Elegant Interface" width="100%">
  <br><br>
  <img src="https://i.imgur.com/ZGcjnkl.png?fb" alt="In-App Store Integration" width="100%">
  <br><br>
  <img src="https://i.imgur.com/tXsvNS7.png?fb" alt="Real-Time Live Progress Bars" width="100%">
  <br><br>
  <img src="https://i.imgur.com/f3itvaX.png?fb" alt="Library & History Tracking" width="100%">
  <br><br>
  <img src="https://i.imgur.com/3Ilf0JQ.png?fb" alt="Completed Batch" width="100%">
  <br><br>
</div>
