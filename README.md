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

<p align="center"><img src="images/01-library-light.png" width="70%" alt="Library workspace in the light theme"><br><em>Light theme</em></p>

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

Upgrading from v0.4.x: install over the previous version. Your compatibility history is kept; the
old local library checkout is no longer used and can be deleted once you no longer need it.

### Keep the app up to date

The Library is served online and gains new data over time (for example color swatches). An older
app keeps working with a newer Library: it simply ignores data it does not know yet. So if a feature
described in the release notes is missing, or a value shows as **Unknown**, first install the
[latest release](https://github.com/NeoMod/BBRFIDManager/releases/latest) over your current one
(settings, compatibility history and written-tag records are kept). If you already have the latest
app, the Library may still be rolling out the matching data; use **Refresh Library** again later.

The app tells you itself: about once a day it asks GitHub for the latest release and, when a newer
one exists, shows a notice with a link to its release page. It never downloads or installs anything.
**Dismiss** hides the notice for that version; turn the check off with **Check for new releases**
below the theme selector.

## Using the app

| Workspace | Use it for |
|---|---|
| **Library** | Library status and refresh; search; Category and Material (star your favourites), then color tiles and Source UID tiles with spool weight and production date; compatibility, written and spool-weight filters; **Copy label** (material, color, UID) for the spool. |
| **Read** | RDV4 build and COM-port setup, read-only tag information and UID check, selected-profile dump reads. |
| **Write** | An explicitly confirmed fixed restore with full readback comparison for eligible source profiles; how often this computer has written the source; **Copy label** after a verified write. |
| **Compatibility** | Local Working / Untested / Not Working / Needs Retest results, notes, import and export; the list of tags written from this computer (with its own export and import). |
| **Commands** | A copyable `hf mf restore` command for running in your own Proxmark3 client. |

### Compatibility statuses

| Status | Meaning |
|---|---|
| **Working** | You confirmed that this exact source UID and dump were accepted by an AMS. |
| **Untested** | No local result exists for this exact source dump. |
| **Not Working** | You marked this source dump as failed or not accepted. |
| **Needs Retest** | The UID has history, but its dump fingerprint has changed since. |

Statuses are your own observations and are never changed automatically, nor sent anywhere.

### Invalid and Blocked profiles

A few Source UID tiles show **INVALID** or **BLOCKED** in place of a status. Neither can be written to
a tag:

| Badge | Meaning |
|---|---|
| **INVALID** | The source is incomplete: its dump or key file is missing. |
| **BLOCKED** | The Library withheld this source. It is quarantined or retired, or its files failed the Library's checks: for example, several conflicting dump files in one folder, or a folder name that does not match the dump. It is also shown when a downloaded copy fails the app's own verification. |

They stay in the list on purpose. The Library mirrors the upstream collection as it is, so you can
see that a UID exists and why it cannot be used, rather than wondering where it went. Select a tile
to see the exact reason under **Source integrity**. A blocked source becomes usable again once the
upstream data is corrected and the Library is updated. Choosing a color never selects one of these
tiles automatically.

A tile with an **ⓘ** mark has a folder name that differs from the UID in its dump (for example
`930AC109 - 250g`). The tile shows the UID that a written tag will carry, with the folder name below.

### Tag-state badges

After a read-only information read, a badge reports what the reader observed: **Rewrite-capable
(Gen4 GDM/USCUID)**, **Magic: unexpected family**, **Not writable: NTAG/Ultralight**, **Not magic
reported**, or **Unchecked**. Badges describe reader output only; they do not guarantee AMS acceptance.

## Safety

> **FUID programming can be irreversible for some tag types.** Confirm hardware-specific procedures
> independently before programming.

- BBRFID Manager runs only its own fixed Proxmark3 actions. It does not flash firmware, invoke
  `pm3.bat`, accept arbitrary commands or modify source dumps.
- A successful readback proves that the tag matches the selected source bytes — not that a given AMS
  will accept it.
- An upstream `✅` marks available source data, not a verified clone on your AMS.
- Network use: the verified Library service, and (unless turned off) one daily request to GitHub's
  public release information for the update notice. Your history and written-tag records stay on
  this computer.

## Troubleshooting

| Problem | What to check |
|---|---|
| **Library does not load on first start** | Check your internet connection, then use **Refresh Library**. A verification error means the downloaded data was refused for safety; retry later and report it if it persists. |
| **COM port is missing** | Connect the RDV4, wait for Windows to enumerate it, use **Refresh COM Ports**, then confirm the right `COM<number>`. |
| **PM3 reports a DLL/setup problem** | Keep the extracted RDV4 folder intact and confirm it works through its `pm3.bat`; the app uses that build's `client/proxmark3.exe`. |
| **Read UID does not match the source** | Recheck the physical tag and the selected Source UID. |
| **A feature from the release notes is missing, or values show as Unknown** | Install the [latest release](https://github.com/NeoMod/BBRFIDManager/releases/latest); an older app ignores Library data it does not know. Already up to date? **Refresh Library** later, the Library may still be updating. See [Keep the app up to date](#keep-the-app-up-to-date). |

More help, and what to remove from logs and screenshots before posting, is in [SUPPORT.md](SUPPORT.md).

## Release history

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
