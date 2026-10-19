# ForgeLabsSoft Scoop bucket

[![Tests](https://github.com/ForgeLabsSoft/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/ForgeLabsSoft/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/ForgeLabsSoft/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/ForgeLabsSoft/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for ForgeLabsSoft's Windows tools.

## Install

```pwsh
scoop bucket add forgelabs https://github.com/ForgeLabsSoft/scoop-bucket
scoop install forgelabs/driveforge
```

## Apps

| App | Version | What it is |
| --- | --- | --- |
| [driveforge](bucket/driveforge.json) | [![Version](https://img.shields.io/github/v/release/ForgeLabsSoft/driveforge?label=&color=informational)](https://github.com/ForgeLabsSoft/driveforge/releases/latest) | Create bootable Windows USB drives, clone or back up your PC, recover deleted files, securely wipe drives and check drive health. GPLv3, a single portable executable, no ads, no telemetry, works offline. |

### Before you install DriveForge

- **It needs administrator rights.** DriveForge writes raw disk sectors, so it is marked
  `requireAdministrator` and will prompt for elevation every time it starts — including when
  launched from a shim.
- **It is not code-signed.** SmartScreen may warn on first run. Why, and how to verify a
  download yourself, is in the project's
  [code signing policy](https://github.com/ForgeLabsSoft/driveforge#code-signing-policy).
  Every release carries a `SHA256SUMS.txt` and a GitHub build-provenance attestation.
- **Settings and logs live outside the Scoop directory**, in `%LocalAppData%\DriveForge`.
  There is nothing to `persist`, and `scoop uninstall driveforge` leaves that folder behind —
  delete it by hand if you want no trace.
- Some antivirus products flag the binary. A program that writes raw sectors and makes
  bootable drives looks, to a scanner, a lot like something that should not.

## How updates get here

Each manifest declares `checkver` against the app's GitHub releases and an `autoupdate` block
that reads the hash from the release's own `SHA256SUMS.txt` — so an update installs the binary
GitHub published, never one built somewhere else. The `Excavator` workflow runs that check
every four hours and commits the new version by itself.

## Problems

A bad hash, a dead URL or a manifest that installs the wrong thing belongs
[in this repository's issues](https://github.com/ForgeLabsSoft/scoop-bucket/issues). A problem
with an application itself belongs in that application's own tracker — for DriveForge,
[ForgeLabsSoft/driveforge](https://github.com/ForgeLabsSoft/driveforge/issues).

## License

The bucket scaffolding comes from
[ScoopInstaller/BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate) and stays in
the public domain (see [LICENSE](LICENSE)). The manifests are metadata, not the programs:
each application keeps its own license — DriveForge is GPL-3.0-only.
