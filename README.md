BatoHub
BatoHub is a controller-friendly extension manager for Batocera. It complements Batocera's built-in Control Center; it does not replace it. Install independent modules such as ReShade from its catalog.
Current preview: BatoHub 0.2.0 RC2 (Core 0.9.8, Custom UI 0.1.24, Hotkey Service 0.6.1). This is an experimental pre-release, validated on one x86_64 Batocera system with NTFS userdata. Other hardware and OS configurations are not yet validated.
Download and install
Download batohub-0.2.0-rc2.pyz and its .sha256 file from Releases. Verify the release checksum before running it. Back up your userdata, configuration and presets. ReShade is not bundled.
Copy the two downloaded files to a dedicated directory on Batocera (for example /userdata/backups/batohub-rc2), using SSH/SCP. Connect as root. Close games, BatoHub and the system Control Center. All commands below run in a Batocera SSH shell.
cd /userdata/backups/batohub-rc2
sha256sum -c batohub-0.2.0-rc2.pyz.sha256 && \
python3 -B batohub-0.2.0-rc2.pyz verify && \
python3 -B batohub-0.2.0-rc2.pyz check
For a fresh installation only, proceed if the check prints MODE: FRESH. Do not install over existing BatoHub or legacy ReShade code. Unknown files or incompatible hotkeys must be investigated, not deleted blindly.
/etc/init.d/S31emulationstation stop
python3 -B batohub-0.2.0-rc2.pyz install && \
/etc/init.d/S31emulationstation start
If an operation fails, stop and save the exact output; do not repeatedly run install or delete recovery data. EmulationStation may remain stopped. See the release notes for limitations.
Hold L3 + R3 for one second to open BatoHub. Use Catalog to check and install ReShade separately.
RC1 migration
Only the exact original RC1 without installed, disabled or archived modules, pending operations, or residual legacy code/cache is supported. Modified development builds are unsupported. Back up first, close games and menus, then use migration-check with the same RC2 archive. If the check succeeds, stop EmulationStation and run python3 -B batohub-0.2.0-rc2.pyz migrate; restart EmulationStation after success. An interrupted migration must be resumed explicitly with the same archive, not with recover. Full migration rollback and automatic migration completion at boot are not available. If any check fails, do not force migration.
Removal
Remove all installed, disabled and archived modules using BatoHub first. To preserve ReShade presets, choose the permanent module removal option that keeps presets, not removal with presets. Close games and menus. Keep the same installer file available.
cd /userdata/backups/batohub-rc2
/etc/init.d/S31emulationstation stop
python3 -B batohub-0.2.0-rc2.pyz remove && \
/etc/init.d/S31emulationstation start
Removal archives the owned BatoHub directory in /userdata/system/batohub-recovery/ and preserves external user presets. Do not manually delete this recovery directory. status reports ownership/installation state. recover is for interrupted installation or removal, not RC1 migration; investigate errors before invoking it.
Update policy and limitations
The preview includes a transactional core update engine, independent startup recovery, rollback and version acceptance. Core updates/rollback currently require no installed, disabled or archived modules and no conflicting pending operations. The bridge only supports reviewed versions 0.9.8/0.9.9; 0.9.9 was a synthetic test, not a public release. No end-to-end live GitHub core update has been verified. Pre-releases are not automatically selected by the current releases/latest clients. Do not treat this release as an upgrade package for a modified installation.
Repositories
BatoHub Custom UI
BatoHub ReShade
BatoHub Catalog
License
MIT for BatoHub's own code (see LICENSE included in the installer). Separate modules have their own licenses and third-party notices. BatoHub is an independent community project, not an official Batocera component.
