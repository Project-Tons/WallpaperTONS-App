# Contributing to WallpaperTONS

Thanks for taking the time to help. This repository hosts the project's documentation,
release assets, and issue tracker; the application is a C#/WPF desktop app for
Windows 10/11 x64.

## Before you start

- **Security problems** do not belong in the issue tracker — follow [SECURITY.md](./SECURITY.md).
- **Usage questions and bug reports** go through the issue templates. Please search
  existing issues and the [Troubleshooting](./README.md#troubleshooting) section first.
- **Large features** deserve a design discussion before code. Open an issue describing
  the problem, your proposed approach, and the alternatives you rejected.

## Building from source

Required on the development machine:

| Tool | Notes |
| :--- | :--- |
| Windows 10 (19041+) or Windows 11, x64 | WPF and DWM interop are Windows-only |
| .NET SDK | Use the version pinned in `global.json` when present |
| Visual Studio 2022 *or* JetBrains Rider | With the **.NET desktop development** workload |
| Microsoft Edge WebView2 Runtime | Ships with Windows 11; install it manually on Windows 10 |
| Git | — |

```powershell
git clone https://github.com/Project-Tons/WallpaperTONS-App.git
cd WallpaperTONS-App
dotnet build
dotnet run --project <desktop-project>
```

The AI upscaling feature needs ONNX model files that are too large for Git. They are
downloaded on demand at runtime; do not commit model weights, `bin/`, `obj/`, or any
`%APPDATA%` content.

## Coding guidelines

- Follow the existing MVVM structure and keep view models free of UI-thread blocking work.
- Every P/Invoke into `dwmapi.dll`, `user32.dll`, or the registry needs a comment stating
  the purpose, the failure mode, and how the original state is restored.
- Anything that mutates the user's taskbar must be **reversible**: restoring the previous
  state is not optional, including when the process is killed.
- Never log file paths, user names, or machine identifiers at a level users are expected to share publicly.
- Validate every message coming from the WebView2 bridge; treat it as untrusted input.
- Keep user-facing strings in resources rather than inline literals.

House style is enforced by [`.editorconfig`](./.editorconfig).

## Pull requests

1. Branch from `main`; name branches `fix/taskbar-restore` or `feat/store-search`.
2. Keep commits focused and write messages in the imperative mood
   (`Fix taskbar state not restoring after kill`).
3. Update [CHANGELOG.md](./CHANGELOG.md) under **Unreleased** for any user-visible change.
4. If you change behaviour, include a screenshot or a short screen recording.
5. Make sure `main` still builds and the docs check passes before requesting review.

The PR template contains the full checklist.

## Documentation and assets

- Documentation is written in plain Markdown; keep lines readable and avoid raw HTML
  beyond the existing centred blocks in the README.
- Screenshots: 16:9, at most 1280 px on the long edge, JPEG or WebP under ~150 KB, and
  always include a descriptive `alt` and a `width`. Do **not** hard-code `height`: GitHub
  caps image width inside table cells, and a fixed height then squashes the aspect ratio.
- Every image you add must live under `assets/` and its path must resolve. The
  `docs-check` workflow fails the build on broken references and on filenames containing spaces.
- New logos or icons should be provided as SVG with no embedded raster data.

## Release checksums

The full release procedure lives in [docs/MAINTAINING.md](./docs/MAINTAINING.md). In short:
every release must ship a `SHA256SUMS.txt` asset. The `release-checksums` workflow
attaches it automatically when Actions is available; when it is not, generate and attach
it by hand:

```powershell
.\scripts\New-Checksums.ps1 -Path .\dist
```

Then attach `dist\SHA256SUMS.txt` to the release page and paste the main asset's hash
into the release notes. The file uses the GNU `sha256sum` format, so it also verifies on
Linux with `sha256sum -c`.

To check a downloaded folder before publishing, run the same script with `-Verify` — it
exits non-zero on any mismatch, missing file, or malformed line, and it is safe to hand
to end users.

## Licence of contributions

This project is licensed under the Apache License 2.0 (see [LICENSE](./LICENSE) and
[NOTICE](./NOTICE)). By submitting a pull request you agree that your contribution is
licensed under the same terms — inbound equals outbound — including the patent grant in
Section 3 of the licence. Do not paste
code from projects with incompatible licences, and do not commit assets you do not have
the right to redistribute.

## Code of conduct

Be direct about code and generous with people. Harassment, personal attacks, and
dismissive behaviour toward newcomers are not acceptable; maintainers may close or
block without further discussion.
