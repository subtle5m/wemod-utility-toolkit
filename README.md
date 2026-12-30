# WeMod Pro

<img src="media/icon.svg" alt="WeMod Pro icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ⚡ **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

WeMod Pro targets predictable startup on modern Windows hosts. The release is compiled for 64-bit systems and keeps logs, profiles and temporary files under the install root.

Release archives are full packages rather than delta patches, which simplifies rollback when you need to compare two builds. Diagnostic logs stay local. Keyboard shortcuts and panel density can be tuned per profile without restarting the whole process.

**Direct download:** [https://riftex.cc/r/wemod-pro](https://riftex.cc/r/wemod-pro)

- SHA-256 checksums listed next to each asset
- Portable x64 package (no installer)
- Release page with ZIP builds
- Version badge on the release header

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🌐 Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.
- Font scale can be adjusted without restarting the process.
### 🔄 Updates
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Release notes list breaking config changes when they occur.
- Side-by-side version folders are supported by design.
### ⌨️ Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Keyboard-only navigation covers the main grid and search results.
### 🖥️ Desktop Integration
- Runs from an isolated portable directory.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- High-contrast panel theme is available from global settings.
## Default Configuration Profile

```json
{
  "package": "wemod-pro-portable",
  "target": "WeMod Pro",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Troubleshooting
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.
- If the panel does not open, verify the portable folder is not marked read-only.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Diagnostic exports stay local unless you choose to attach them to an issue.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Startup Path
- Cold start loads only the modules referenced by the active profile.
- Warm start reuses the local cache when the install drive is fast enough.
- Optional GPU paths fail soft and fall back without aborting the process.
- A short status line in the log marks which backend was selected.

## File Layout
- `bin/` holds the main executable and companion libraries.
- `media/` and `docs/` stay optional and can be removed on constrained disks.
- `logs/` rotates automatically with a bounded size policy.
- Temporary extract folders can be deleted after the first successful launch.

## Profile Isolation
- Each extracted copy keeps its own `profiles/` tree next to the binary.
- Switching machines is a folder copy; no registry keys are required.
- Broken profiles are renamed with a `.bad` suffix instead of crashing startup.
- Export helpers can pack a single profile for sharing between installs.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`game-trainer-2026` · `hot-reload-config` · `trainer-hub` · `windows-x64` · `portable-x64` · `wemod-pro-portable` · `software-engineering` · `game-library` · `pc-trainer-pack` · `install-wemod-pro` · `trainer-toolkit` · `local-profiles` · `wemod-pro-setup` · `setup-wemod-pro` · `open-source` · `windows-utility-2026` · `wemod-for-pc` · `utility` · `developer-tools` · `portable-app`

### Topics
`windows-x64` · `game-trainer-2026` · `portable-x64` · `2026-release` · `trainer-toolkit` · `wemod-pro-setup`
