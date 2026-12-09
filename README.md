# BatoHub

**A controller-friendly extension manager for Batocera.**

![Release](https://img.shields.io/badge/Release-0.2.0_RC2-blue)
![Platform](https://img.shields.io/badge/Platform-Batocera-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Public_Preview-yellow)

[Download BatoHub](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2) · [ReShade](https://github.com/surdovvadym/BatoHub-ReShade) · [Report an issue](https://github.com/surdovvadym/BatoHub/issues)

---

## About

BatoHub is an independent, modular extension manager for Batocera, designed to provide additional features through a unified, gamepad-friendly interface.

It complements Batocera's built-in Control Center rather than replacing it.

## Features

- Gamepad-friendly graphical interface
- Independent module management
- GitHub-powered module catalog
- ReShade integration
- Module installation, archiving and restoration
- User preset preservation
- Transactional core update engine
- Rollback and integrity verification
- Startup recovery mechanisms

## Current release

| Component | Version |
| :--- | :--- |
| BatoHub Installer | 0.2.0 RC2 |
| BatoHub Core | 0.9.8 |
| Custom UI | 0.1.24 |
| Hotkey Service | 0.6.1 |
| ReShade | 0.8.4.0 (optional) |

> [!WARNING]
> This is an experimental pre-release. Back up your configuration, userdata and presets before installation. Live validation has been performed on one x86_64 Batocera system with NTFS userdata.

## Installation

### 1. Download

Download the installer and matching SHA-256 file from the [Releases](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2) page.

- `batohub-0.2.0-rc2.pyz`
- `batohub-0.2.0-rc2.pyz.sha256`

Transfer both files to:

`/userdata/backups/batohub-rc2/`

Connect to Batocera via SSH as root. Close all games and menus.

### 2. Verify

```bash
cd /userdata/backups/batohub-rc2

sha256sum -c batohub-0.2.0-rc2.pyz.sha256 && \
python3 -B batohub-0.2.0-rc2.pyz verify && \
python3 -B batohub-0.2.0-rc2.pyz check
```

Proceed with a fresh installation only if all checks succeed and the installer reports `MODE: FRESH`.

Do not force installation over an existing or unsupported installation.

### 3. Install

```bash
/etc/init.d/S31emulationstation stop

python3 -B batohub-0.2.0-rc2.pyz install && \
/etc/init.d/S31emulationstation start
```

If an operation fails, save the exact output and investigate before retrying. EmulationStation may remain stopped. Do not delete recovery data.

### 4. Open BatoHub

Hold **L3 + R3** for one second.

ReShade can be installed separately from the BatoHub catalog.

---

## Available modules

### ReShade

An independent graphics enhancement module for Batocera.

- Post-processing effects
- Gamepad-friendly interface
- Compact and full-size overlays
- Preset management
- Independent installation and removal

[Explore BatoHub ReShade](https://github.com/surdovvadym/BatoHub-ReShade)

---

## Advanced management

<details>
<summary><b>Migration from RC1</b></summary>

Only the exact, unmodified RC1 installation is supported.

No installed, disabled or archived modules, pending transactions or residual legacy code/cache may be present.

Back up your data, close games and menus, and verify the RC2 archive before proceeding.

```bash
cd /userdata/backups/batohub-rc2

python3 -B batohub-0.2.0-rc2.pyz migration-check
```

Only if the migration check succeeds:

```bash
/etc/init.d/S31emulationstation stop

python3 -B batohub-0.2.0-rc2.pyz migrate && \
/etc/init.d/S31emulationstation start
```

Resume interrupted migration using the same installer and the `migrate` command, not `recover`.

Automatic boot continuation and whole-migration rollback are not available. Do not force failed migrations.

</details>

<details>
<summary><b>Uninstallation</b></summary>

Remove all installed, disabled and archived modules through BatoHub first.

To preserve ReShade presets, choose the permanent module removal option that keeps presets.

Close games and menus.

```bash
cd /userdata/backups/batohub-rc2

/etc/init.d/S31emulationstation stop

python3 -B batohub-0.2.0-rc2.pyz remove && \
/etc/init.d/S31emulationstation start
```

The installer archives the owned BatoHub installation under:

`/userdata/system/batohub-recovery/`

External user presets are preserved. Do not manually delete the recovery directory.

</details>

<details>
<summary><b>Known limitations</b></summary>

- Core updates and rollback require no installed, disabled or archived modules and no conflicting pending transactions.
- The current core update bridge supports reviewed preview versions 0.9.8 and 0.9.9 only.
- Version 0.9.9 was a synthetic test target, not a public release.
- End-to-end core updates from live GitHub releases have not been verified on the real UI.
- Pre-releases are not automatically selected by current releases/latest clients.
- Modified RC1 installations are unsupported.
- RC1 migration was tested in isolated fixtures.
- Physical power loss has not been tested.
- Broader hardware compatibility has not yet been validated.

See the full release notes for additional information.

</details>

## Testing

Candidate 07 validation results:

| Test suite | Result |
| :--- | ---: |
| Local isolated laboratory | 101/101 |
| Batocera NTFS laboratory | 101/101 |
| Live services and interface | 10/10 |
| Core update and rollback | 9/9 |
| ReShade compatibility | 11/11 |
| Original system restoration | 10/10 |
| **Total check executions** | **242/242** |

The total includes repeated regression checks and live checklist items, not 242 unique scenarios.

## Project ecosystem

| Repository | Description |
| :--- | :--- |
| [BatoHub](https://github.com/surdovvadym/BatoHub) | Core and installer |
| [BatoHub Custom UI](https://github.com/surdovvadym/BatoHub-CustomUI) | Graphical interface |
| [BatoHub ReShade](https://github.com/surdovvadym/BatoHub-ReShade) | Graphics enhancement module |
| [BatoHub Catalog](https://github.com/surdovvadym/BatoHub-Catalog) | Official BatoHub module catalog |

## License

BatoHub's own code is licensed under the [MIT License](LICENSE).

Separate modules have their own licenses and third-party notices.

---

*BatoHub is an independent community project and is not an official Batocera component.*

Copyright © 2026 Vadym Surdov
