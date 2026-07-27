---
type: technical-history
status: incomplete
last_updated: 2026-07-27
---

# Nkoarisambu 2024 Storage Model

## Known client layout

Each Ubuntu client combined three storage behaviors:

1. `share` was mounted from an SMB network share on the local Raspberry Pi server;
2. `Downloads` and `Documents` were mounted from a separate persistent client partition;
3. the ordinary home-directory state was replaced with a clean copy after reboot.

```text
share                         network storage; server-dependent
Downloads and Documents      persistent local partition
ordinary home state          reset after reboot
```

`Downloads` and `Documents` were not part of the reset area. It is therefore incorrect to describe the mechanism as deleting all user files on reboot.

## Observed condition in 2026

- The original local server was not operational and was found without an SD card.
- Staff reported that its SD card had been used to replace a failed client card.
- The original 1 TB USB content drive produced I/O errors and could not be recovered.
- The `share` mount was therefore inactive.
- Before repair, the persistent partition exposed through `Downloads` and `Documents` was approximately 6 GB.
- Vitali identified the small partition size as a configuration mistake in the team's 2024 installation.
- Teachers used those directories for persistent teaching material.
- Staff reported that the limited capacity forced a teacher to delete another subject teacher's material before adding new files.

## 2026 client reflash

On 2026-07-26, the team:

1. backed up the existing persistent files from all nine working clients to Vitali's laptop;
2. flashed the clients from a common plain Ubuntu image;
3. resized the persistent partition to approximately 20 GB;
4. restored the backed-up files.

One client SD card produced I/O errors during flashing and was replaced. The tenth client received an SD card but still did not boot and was taken for diagnosis.

## Operational communication

Teachers learned the difference between reset and persistent locations through experience and informal handover. The model was not clearly documented for them, and some of that knowledge was lost as teachers changed.

This was a system communication and continuity problem, not teacher error.

## Missing technical details

- underlying block devices and partition table;
- filesystem type and mount configuration;
- exact SMB configuration and authentication model;
- behavior when a persistent mount fails;
- user-interface presentation of reset and persistent locations.

## Evidence

- [`../../ujima-fieldbook/sites/nkoarisambu/2024-installation.md`](../../ujima-fieldbook/sites/nkoarisambu/2024-installation.md)
- [`../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../../ujima-fieldbook/field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../../ujima-fieldbook/field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
