# focrel-releases

Binary distribution mirror for [Focrel](https://focrel.com) — a context-switching focus app for macOS.

## What this repo is

This repo exists **only** to host release artefacts so they're anonymously downloadable. The source code lives in a separate private repo. When a new version ships, CI builds the `.dmg` and publishes it here as a GitHub Release — that's the whole lifecycle.

Every Release contains:

- `Focrel_<version>_universal.dmg` — the installer
- `Focrel.app.tar.gz` + `Focrel.app.tar.gz.sig` — the updater bundle + minisign signature the in-app auto-updater reads
- `latest.json` — the update manifest the Tauri updater fetches on every launch

## Download

**→ [focrel.com/download](https://focrel.com/download)** has the current version, install instructions, and release notes.

If you prefer to grab the binary directly, the latest DMG is always at:

```
https://github.com/jubayeramb/focrel-releases/releases/latest/download/Focrel_<version>_universal.dmg
```

## First-launch on macOS 15+

Focrel is unsigned during the beta — macOS Gatekeeper will block the first launch. One of:

```bash
# Terminal, one-liner (strips quarantine):
xattr -cr /Applications/Focrel.app
```

Or: System Settings → Privacy & Security → scroll to "Focrel was blocked…" → **Open Anyway**. Either is only needed once.

Apple Developer code-signing lands in v1.0 and this step goes away.

## Issues, feedback, contributions

All tracking and development happens on the source repo, not here. If you have an issue to report or an idea to share, please reach out via [focrel.com](https://focrel.com) — there's a contact link in the footer.

## License

The binaries distributed here are provided under the same terms as the Focrel source. See [focrel.com](https://focrel.com) for current licensing.
