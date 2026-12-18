<p align="center">
  <img src="Assets/AppIcon/CodexVault-Transparent-Large.png" width="180" alt="CodexVault app icon">
</p>

# CodexVault for macOS – Verified Local Codex & Project Backups

[Deutsch](README.de.md)

> **End of Life:** CodexVault is no longer maintained and will not receive further updates.

CodexVault is a local macOS backup and restore app for creating verified backups of selected work folders, OpenAI Codex-related data and ChatGPT exports, then restoring them into new folders without overwriting existing files. It does not upload data or run silent backups.

## Features

- Verified ZIP backups for one or more selected projects, with source previews,
  reusable profiles, custom multi-source names, destination-health checks,
  SHA-256 integrity checks, selective restore, and Finder links.
- Local ChatGPT-export backup support for `conversations.json` files and ZIP
  exports, plus project suggestions that never add a folder without confirmation.
- Password-protected normal backup packages; passwords are never stored.
- Complete local ZIP backups for detected Codex app data, the visible workspace,
  and selected project roots, with progress, verification, retention, project
  search, and an optional daily or weekly schedule while CodexVault is open.
- Persistent Archive with Finder, integrity-check, and direct-restore actions,
  plus local Codex storage review and confirmation-based cleanup of selected
  unassigned records.
- English and German interface; permanent, data-minimizing AI help; official
  GitHub and Discord links; compact backup layout; and four visual themes:
  Liquid Glass, Full Glass, Graphite & Lime, and Midnight.

## Screenshots

<table>
  <tr>
    <td align="center"><a href="docs/images/overview.png"><img src="docs/images/overview.png" width="280" alt="CodexVault Overview"></a><br><sub>Overview and AI help</sub></td>
    <td align="center"><a href="docs/images/backup.png"><img src="docs/images/backup.png" width="280" alt="CodexVault Backup"></a><br><sub>Normal backup</sub></td>
    <td align="center"><a href="docs/images/full-backup.png"><img src="docs/images/full-backup.png" width="280" alt="CodexVault expanded backup view"></a><br><sub>Expanded backup view</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/images/restore.png"><img src="docs/images/restore.png" width="280" alt="CodexVault Restore"></a><br><sub>Restore</sub></td>
    <td align="center"><a href="docs/images/archive.png"><img src="docs/images/archive.png" width="280" alt="CodexVault Archive"></a><br><sub>Archive</sub></td>
    <td align="center"><a href="docs/images/settings.png"><img src="docs/images/settings.png" width="280" alt="CodexVault Settings"></a><br><sub>Settings and themes</sub></td>
  </tr>
</table>

Select a compact preview to open the privacy-clean original at full size.

## Documentation

- [English manual (PDF)](docs/CodexVault-Manual-EN.pdf)
- [Deutsches Handbuch (PDF)](docs/CodexVault-Handbuch-DE.pdf)
- [Project context for new Codex chats](PROJECT_CONTEXT.md)
- [Current development tasks](NEXT_STEPS.md)

## Requirements and local start

CodexVault requires macOS 26 and Xcode 26.6 or newer. The app, local bundle
scripts, and packaging use only macOS/Xcode tools, including `/bin/bash`; no
Homebrew package is required. The optional PDF-manual generator additionally
requires Python 3 with `reportlab`.

To run the Swift Package locally:

```zsh
swift run
```

For local bundles, use the scripts in `Scripts/`:

```zsh
Scripts/build-development.sh
Scripts/build-beta.sh
Scripts/build-final.sh
```

The scripts build locally only. They do not publish an app.

## Gatekeeper notice for Beta and Final builds

CodexVault Beta and Final builds are deliberately ad-hoc signed and not
notarized. macOS may therefore block their first launch. Download the DMG
(recommended) or ZIP only from the official release.
Open the DMG and drag the app onto its included **Applications** link.

On current macOS versions, if Gatekeeper blocks CodexVault:

1. Try to open `CodexVault.app` normally once so macOS registers the blocked launch.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** for CodexVault.
4. Confirm the warning by clicking **Open** and authenticate if macOS asks you to.

The **Open Anyway** option is only shown for a limited time after the blocked launch attempt. Only override Gatekeeper for a CodexVault build obtained from the official GitHub release. This creates an exception for that specific app and does not disable Gatekeeper system-wide.

See [Apple's instructions for safely opening apps](https://support.apple.com/102445).
Each release includes its own privacy report with SHA-256 checksums for both
artifacts.

## Privacy and releases

CodexVault works locally. Normal backups exclude typical secrets and build
artifacts. Complete backups can contain sensitive local Codex data and must be
stored only in a trusted destination.

Dev app bundles are never packaged or published. Each separately authorized
Beta or Final release contains both a DMG (with an **Applications** link) and a
ZIP, plus a completed privacy report with both SHA-256 checksums as a separate
release attachment. See
[the release privacy-report template](docs/RELEASE_PRIVACY_REPORT_TEMPLATE.md).

## Community

Questions, feedback and discussions are welcome on [Discord](https://discord.gg/Zy93AaYFaj).

## Repo activity

![Repobeats analytics image](https://repobeats.axiom.co/api/embed/b65ca8b64e053d898277ea35a3e896e0fa193e64.svg "Repobeats analytics image")

## License

CodexVault is licensed under the [GNU GPL v3.0](LICENSE).
