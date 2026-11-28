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

## Source availability

The application source is not yet published in this repository. Until it is, the only
things you can contribute here are documentation, release notes, issue triage, and the
`assets/` artwork. This file describes the workflow that will apply once the source
lands, so nothing has to be renegotiated later.

## Building from source (once published)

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

## Licence of contributions

This project is MIT-licensed. By submitting a pull request you agree that your
contribution is licensed under the same terms — inbound equals outbound. Do not paste
code from projects with incompatible licences, and do not commit assets you do not have
the right to redistribute.

## Code of conduct

Be direct about code and generous with people. Harassment, personal attacks, and
dismissive behaviour toward newcomers are not acceptable; maintainers may close or
block without further discussion.
