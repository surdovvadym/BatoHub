<p align="center">
  <img src="batohub-banner.jpg" alt="BatoHub — Extend your Batocera experience" width="100%">
</p>

<h1 align="center">BatoHub</h1>
<p align="center"><b>Extend your Batocera experience.</b><br>Independent extensions, one controller-friendly hub.</p>

<p align="center">
  <a href="https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2"><img alt="Public preview RC2" src="https://img.shields.io/badge/Public%20Preview-0.2.0%20RC2-B6F500?style=flat-square&labelColor=171F24"></a>
  <img alt="Platform: Batocera" src="https://img.shields.io/badge/Platform-Batocera-A5B4BD?style=flat-square&labelColor=171F24">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-B6F500?style=flat-square&labelColor=171F24"></a>
</p>
<p align="center">
  <a href="https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2"><b>Download RC2</b></a> &nbsp;·&nbsp;
  <a href="#quick-install">Quick Install</a> &nbsp;·&nbsp;
  <a href="https://github.com/surdovvadym/BatoHub-ReShade">ReShade</a> &nbsp;·&nbsp;
  <a href="https://github.com/surdovvadym/BatoHub/issues">Report an issue</a>
</p>

---

BatoHub is an independent, modular extension manager for Batocera. It brings additional features into one gamepad-friendly interface and complements, rather than replaces, Batocera's built-in Control Center.

## Features

| | |
| :--- | :--- |
| **Controller-first interface** | Open BatoHub by holding **L3 + R3** for one second. |
| **Modular extensions** | Install, archive, restore and remove modules independently. |
| **GitHub catalog** | Discover supported extensions, including ReShade. |
| **Graphics enhancement** | Use ReShade's effects, presets, compact and full-size overlays. |
| **Data preservation** | Preserve user presets when removing module software. |
| **Update infrastructure** | Transactional core update engine, integrity checks, rollback and startup recovery. Preview restrictions apply. |

## Quick Install

> [!WARNING]
> RC2 is an experimental public pre-release. Back up your configuration, userdata and presets. Live validation was performed on one x86_64 Batocera system with NTFS userdata; broader hardware and OS compatibility is not yet validated. Do not force installation over an existing or unsupported setup.

### Open a Batocera shell (choose one method)

**Option A — SSH from another computer (recommended)**

Connect your computer and Batocera to the same local network. Make sure SSH is enabled in Batocera and find its IP address in Network Settings. Open Windows PowerShell, Windows Terminal, or a Linux/macOS terminal and connect:

```bash
ssh root@batocera.local
```

If the hostname does not resolve, use the actual IP address of your Batocera machine (example only):

```bash
ssh root@192.168.1.100
```

Authenticate with your Batocera root password (the factory default is `linux` if unchanged). Verify the host identity when connecting for the first time. Password entry may not display any characters. Use a unique root password and do not expose SSH to the public internet.

**Option B — Local console on Batocera**

Connect a keyboard directly to the Batocera machine. On supported systems, press **Ctrl + Alt + F5** to open a separate text console (TTY), then log in as `root`. A separate TTY is preferable to a graphical terminal for installation because the installer procedure stops EmulationStation. After successful installation and restart, return to the graphical session (normally **Ctrl + Alt + F2**). Console shortcuts may vary by Batocera version/platform.

See the [Batocera SSH and local terminal guide](https://wiki.batocera.org/access_the_batocera_via_ssh) for details.

Both methods lead to the Batocera shell. The following commands run **on Batocera**, not in the Windows shell before connecting. Keep the SSH or TTY session open until the installation finishes.

### 1. Download and verify from GitHub

Close running games, BatoHub and the system Control Center; leave EmulationStation running for this step. Internet access and `curl`, `sha256sum` and Python 3 are required. Run in the **Batocera root shell** (SSH or local TTY).

```bash
mkdir -p /userdata/backups/batohub-rc2 && \
cd /userdata/backups/batohub-rc2 && \
curl -fL -O https://github.com/surdovvadym/BatoHub/releases/download/v0.2.0-rc2/batohub-0.2.0-rc2.pyz && \
curl -fL -O https://github.com/surdovvadym/BatoHub/releases/download/v0.2.0-rc2/batohub-0.2.0-rc2.pyz.sha256 && \
sha256sum -c batohub-0.2.0-rc2.pyz.sha256 && \
python3 -B batohub-0.2.0-rc2.pyz verify && \
python3 -B batohub-0.2.0-rc2.pyz check
```

**Proceed with a fresh installation only if every check succeeds and the installer reports `MODE: FRESH`.** Investigate unexpected files or hotkey conflicts; do not delete them blindly. Existing installations are subject to the migration restrictions below.

<details>
<summary>Alternative: manual download and transfer (SCP)</summary>

Download both the `.pyz` and matching `.sha256` files from the [RC2 release](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2). Transfer them to `/userdata/backups/batohub-rc2/`, then run the following in the Batocera root shell (SSH or TTY):

```bash
cd /userdata/backups/batohub-rc2 && \
sha256sum -c batohub-0.2.0-rc2.pyz.sha256 && \
python3 -B batohub-0.2.0-rc2.pyz verify && \
python3 -B batohub-0.2.0-rc2.pyz check
```

The same `MODE: FRESH` requirement applies.

</details>

### 2. Install

In the same Batocera root shell (SSH or local TTY), with games and menus closed, run:

```bash
cd /userdata/backups/batohub-rc2 && \
/etc/init.d/S31emulationstation stop && \
python3 -B batohub-0.2.0-rc2.pyz install && \
/etc/init.d/S31emulationstation start
```

If an operation fails, save the exact output and investigate before retrying. EmulationStation may remain stopped. Do not delete recovery data.

### 3. Open BatoHub

After a successful restart, you may close SSH or return from the local TTY to the graphical session. Hold **L3 + R3** for one second. Open the **Catalog** to check and install ReShade separately. ReShade is not bundled with the installer.

## Available modules

### ReShade

Independent graphics enhancement for Batocera: post-processing effects, presets, and gamepad-friendly compact and full-size overlays.

[Explore BatoHub ReShade →](https://github.com/surdovvadym/BatoHub-ReShade)

### Roadmap

A game translation and voice module is planned. It is not available in this release.

## Current release

| Component | Version |
| :--- | :--- |
| BatoHub Installer | [0.2.0 RC2](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2) |
| BatoHub Core | 0.9.8 (preview) |
| Custom UI | 0.1.24 (included) |
| Hotkey Service | 0.6.1 |
| ReShade | [0.8.4.0](https://github.com/surdovvadym/BatoHub-ReShade/releases/tag/v0.8.4.0) (optional) |

## Advanced management

<details>
<summary><b>Migration from RC1</b></summary>

Only the exact, unmodified RC1 installation is supported. No installed, disabled or archived modules, pending operations or residual legacy code/cache may be present. Modified development installations are unsupported.

Back up first, close games and menus, and verify the RC2 archive with `sha256sum` and `verify` as above. Run this read-only migration preflight:

```bash
cd /userdata/backups/batohub-rc2 && \
python3 -B batohub-0.2.0-rc2.pyz migration-check
```

Only if the migration check succeeds:

```bash
/etc/init.d/S31emulationstation stop && \
python3 -B batohub-0.2.0-rc2.pyz migrate && \
/etc/init.d/S31emulationstation start
```

Resume an interrupted migration explicitly with `migrate` using the exact same installer archive, not `recover`. Automatic boot continuation and whole-migration rollback are not available. Never force a failed migration preflight.

</details>

<details>
<summary><b>Uninstallation</b></summary>

Remove all installed, disabled and archived modules through BatoHub first. To preserve ReShade presets, choose the permanent module removal option that keeps presets, not removal with presets. Close games and menus. Keep the same installer available.

```bash
cd /userdata/backups/batohub-rc2 && \
/etc/init.d/S31emulationstation stop && \
python3 -B batohub-0.2.0-rc2.pyz remove && \
/etc/init.d/S31emulationstation start
```

Removal archives the owned BatoHub installation under `/userdata/system/batohub-recovery/` and preserves external presets. Do not manually delete this directory. `status` reports ownership and installation state. `recover` is for interrupted installation or removal, not RC1 migration; investigate errors before invoking it.

</details>

<details>
<summary><b>Known limitations and update policy</b></summary>

- Core updates and rollback require no installed, disabled or archived modules and no conflicting pending operations.
- The current bridge only supports reviewed preview versions 0.9.8 and 0.9.9. Version 0.9.9 was a synthetic test target, not a public release.
- End-to-end core updates from a live GitHub release have not been verified on the real UI. ReShade installation from GitHub has been verified.
- Pre-releases are not automatically selected by current `releases/latest` clients.
- Modified RC1 installations are unsupported. RC1 migration was tested in isolated fixtures, including on real NTFS.
- Forced process interruption was tested; physical power loss was not tested.
- The exact public repack differs from Candidate 07 only in its embedded README; it was verified locally, not installed again on real hardware.
- The direct terminal download commands above use the published RC2 assets, but that exact download sequence has not been tested on live Batocera. Installation through SSH was live-tested with Candidate 07; the separate local TTY workflow has not been independently tested.

See the [full release notes](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2) for further details.

</details>

<details>
<summary><b>Testing — Candidate 07</b></summary>

| Test suite | Result |
| :--- | ---: |
| Local isolated laboratory | 101/101 |
| Batocera NTFS laboratory | 101/101 |
| Live services and interface | 10/10 |
| Core update and rollback | 9/9 |
| ReShade compatibility | 11/11 |
| Original system restoration | 10/10 |
| **Total check executions** | **242/242** |

The laboratories simulated services and networking. The total includes repeated regression checks and developer-reported live checklist items, not 242 unique scenarios.

</details>

## Project ecosystem

| Repository | Purpose |
| :--- | :--- |
| [BatoHub](https://github.com/surdovvadym/BatoHub) | Core and installer |
| [BatoHub Custom UI](https://github.com/surdovvadym/BatoHub-CustomUI) | Controller-friendly interface |
| [BatoHub ReShade](https://github.com/surdovvadym/BatoHub-ReShade) | Graphics enhancement module |
| [BatoHub Catalog](https://github.com/surdovvadym/BatoHub-Catalog) | BatoHub module catalog |

## License

BatoHub's own code is licensed under the [MIT License](LICENSE). Separate modules have their own licenses and third-party notices.

---

<p align="center"><b>BatoHub</b> · An independent community project, not an official Batocera component.<br>Copyright © 2026 Vadym Surdov</p>
