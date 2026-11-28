## Summary

<!-- What does this change and why? One or two sentences. -->

## Type of change

- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (existing behaviour or configuration changes)
- [ ] Documentation, assets, or release tooling only

## Related issues

<!-- e.g. Fixes #12 -->

## How was it tested?

- Windows version / build:
- GPU and driver (if rendering, taskbar, or AI upscaling is touched):
- Install type (portable archive / installer / source build):
- Manual steps performed:

## Checklist

- [ ] I updated [CHANGELOG.md](../CHANGELOG.md) under **Unreleased** for user-visible changes.
- [ ] The change builds cleanly and I ran the app on a real Windows machine.
- [ ] Any taskbar or DWM change restores the user's original state, including if the process is killed.
- [ ] New WebView2 bridge input is validated as untrusted.
- [ ] No secrets, personal paths, model weights, or build output (`bin/`, `obj/`) are included.
- [ ] Docs and screenshots are updated if behaviour or UI changed, and image paths resolve.
- [ ] I have the right to redistribute any new asset I added.

## Screenshots / recording

<!-- Required for UI changes. -->
