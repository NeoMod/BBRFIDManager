<p align="center">
  <img src="images/icon.png" width="96" height="96" alt="BBRFID Manager icon">
</p>

<h1 align="center">BBRFID Manager</h1>

<p align="center">
  Browse the public Bambu Lab RFID library, keep your own AMS compatibility notes,<br>
  and program tags through a deliberately constrained Proxmark3 workflow with readback verification.
</p>

<p align="center">
  <a href="https://github.com/NeoMod/BBRFIDManager/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/NeoMod/BBRFIDManager?style=flat-square&color=2563eb"></a>
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows%2010%2B-0078d4?style=flat-square">
  <a href="LICENSE"><img alt="License: PolyForm Noncommercial 1.0.0" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-7c3aed?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/NeoMod/BBRFIDManager/releases/latest"><b>Download for Windows</b></a> ·
  <a href="https://github.com/NeoMod/BBRFIDManager/issues/new/choose">Report a bug or request a feature</a> ·
  <a href="SUPPORT.md">Support</a>
</p>

![BBRFID Manager Library workspace](images/01-library.png)

> **Independent project.** BBRFID Manager is not affiliated with, sponsored by, or endorsed by Bambu
> Lab. Profile data comes from the community
> [Bambu Lab RFID Library](https://github.com/queengooborg/Bambu-Lab-RFID-Library), credited to its
> maintainers and used read-only. This repository hosts releases, documentation and feedback; the
> application source is maintained privately.

## Highlights

- **Ready on first launch.** The Library arrives from a signed online catalog — no Git, no cloning,
  no folders to pick. Pick Category and Material, then a color tile showing the real filament color
  and how many UIDs match your filter, then a Source UID tile.
- **Verified, not just downloaded.** Every catalog and tag dump is checked against signatures and
  hashes anchored in the app before it is used. Tampered or rolled-back data is refused.
- **Fast and offline-friendly.** The last verified Library is shown immediately at startup and
  refreshed in the background; an unchanged catalog is not downloaded again. Without network, the
  saved verified Library stays available.
- **Find the right spool fast.** Search the whole Library, star favourite materials and colors, and
  filter by compatibility, written or not, and spool weight. Each source shows its spool weight and
  production date, read from the tag data, and the newest source is pre-selected.
- **Your compatibility history stays yours.** Mark profiles Working / Not Working with notes; data is
  stored locally per UID and dump fingerprint, and can be exported or imported.
- **Remembers what you wrote.** Every tag write (verified or failed) is recorded on this computer;
  tiles show how often a source was written, and **Copy label** puts material, color and UID on the
  clipboard for the spool.
- **Careful Proxmark3 RDV4 workflow.** Fixed, read-only diagnostics; an explicitly confirmed restore
  followed by a full 64-block readback comparison; or a copyable command if you prefer to run it yourself.
- **Light and dark themes.**

## Screenshots

| | |
|---|---|
| ![Read workspace](images/02-read.png) | ![Write workspace](images/03-write.png) |
| **Read** — configure an extracted RDV4 build, confirm the COM port, inspect tags read-only. | **Write** — review the selected source and reader readiness before an explicitly confirmed restore. |
| ![Compatibility workspace](images/04-compatibility.png) | ![Commands workspace](images/05-commands.png) |
| **Compatibility** — record local AMS results and notes, see the tags written from this computer; export or import both. | **Commands** — copy the exact restore command without the app executing it. |

| ![Library search](images/06-search.png) | ![Library workspace in the light theme](images/01-library-light.png) |
|---|---|
| **Search** — find any material, color, UID or note across the whole Library. | **Light theme** — with starred favourite materials and colors listed first. |

## Requirements

- **Windows 10 or later** with the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)
  (already present on current Windows).
- An **internet connection** for the first Library download. Afterwards the verified Library also
  works offline.
- **Optional: Proxmark3 RDV4.** A manually downloaded, extracted 512 KB Iceman/RRG RDV4 build with
  matching firmware. Confirm the device works through that build's `pm3.bat` before using the app.

## Install

1. Download an installer from the
   [latest release](https://github.com/NeoMod/BBRFIDManager/releases/latest): the `.msi` (recommended)
   or, from v0.6.0, the `-setup.exe`. Both install the same app; keep using the type you started with,
   or uninstall first to switch (settings and compatibility history are kept).
2. Optionally compare its SHA-256 with the value listed in the release notes
   (`Get-FileHash <file> -Algorithm SHA256` in PowerShell).
3. Run it and launch **BBRFID Manager** from the Start menu. If SmartScreen warns that the app is not
   yet widely recognized, check that the file came from this release page before continuing.

To update, install the latest release over your current version; settings and history are kept.
The app shows a notice when a newer release exists. More: [Install and update](https://github.com/NeoMod/BBRFIDManager/wiki/Install-and-Update).

## Documentation

The [wiki](https://github.com/NeoMod/BBRFIDManager/wiki) has step-by-step help:

| Topic | Wiki page |
|---|---|
| Install, update and the update notice | [Install and update](https://github.com/NeoMod/BBRFIDManager/wiki/Install-and-Update) |
| Finding profiles, filters, INVALID / BLOCKED / ⓘ tiles | [Library](https://github.com/NeoMod/BBRFIDManager/wiki/Library) |
| RDV4 build, COM port, read-only reads, tag-state badges | [Proxmark3 setup and reading](https://github.com/NeoMod/BBRFIDManager/wiki/Proxmark3-Setup) |
| Confirmed write, readback check, copyable command | [Writing tags](https://github.com/NeoMod/BBRFIDManager/wiki/Writing-Tags) |
| Working / Untested / Not Working / Needs Retest, export and import | [Compatibility history](https://github.com/NeoMod/BBRFIDManager/wiki/Compatibility-History) |
| What the app connects to and why | [Network and privacy](https://github.com/NeoMod/BBRFIDManager/wiki/Network-and-Privacy) |
| Common problems | [Troubleshooting](https://github.com/NeoMod/BBRFIDManager/wiki/Troubleshooting) |

## Safety

> **FUID programming can be irreversible for some tag types.** Confirm hardware-specific procedures
> independently before programming.

- BBRFID Manager runs only its own fixed Proxmark3 actions. It does not flash firmware, invoke
  `pm3.bat`, accept arbitrary commands or modify source dumps.
- A successful readback proves that the tag matches the selected source bytes, not that a given AMS
  will accept it.
- The app connects only to the BBRFID Library service (the signed catalog, and an anonymous daily
  active-user count you can turn off) and GitHub (tag files and the daily update check). Your history and written-tag records stay on this computer. Details:
  [Network and privacy](https://github.com/NeoMod/BBRFIDManager/wiki/Network-and-Privacy).

For help and reporting problems, see [SUPPORT.md](SUPPORT.md).

## Release history

- **v0.7.3** — Wiki help pages, a shorter update notice, a cleaner Library panel, and an anonymous
  active-user count you can turn off.
- **v0.7.2** — Shows a warning when the same tag data is filed under more than one color.
- **v0.7.1** — Graphite theme: calmer dark and light themes, search and filters on one row, compact
  Library status and Untested marks.
- **v0.7** — Written-tags record with counts on tiles; Library search, favourites and Written /
  Spool weight filters; spool weight and production date for each source; Copy label; a notice when
  a newer release is available.
- **v0.6** — Color tiles with real filament swatches and matching-UID counts replace the Color and
  Source UID dropdowns; v0.6.1 arranges them in an equal-width grid with larger swatches; v0.6.2
  keeps compatibility results with the exact dump, shows the tag UID when a folder name differs, and
  marks unusable profiles BLOCKED.
- **v0.5** — Signed online Library replaces the local Git checkout; instant cached startup with
  background refresh; light/dark themes; faster COM-port discovery; source-integrity checks.
- **v0.4** — Tabbed workspaces, compatibility history import/export, tag-state badges, faster scanning.
- **v0.3** — Confirmed restore with full readback verification.
- **v0.2** — Proxmark3 RDV4 detection and read-only diagnostics.

Full notes for each version are on the [Releases](https://github.com/NeoMod/BBRFIDManager/releases) page.

## License

BBRFID Manager is available under the [PolyForm Noncommercial License 1.0.0](LICENSE), which permits
noncommercial use only. For commercial use, see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).

Bambu Lab is a trademark of its respective owner; it is used here only to describe compatibility.
