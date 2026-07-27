---
type: technical-history
status: incomplete
last_updated: 2026-07-27
---

# Boot-Time Home-Directory Reset

## Purpose

Replace a damaged or modified ordinary user environment with a known clean state during boot.

## Historical use

The mechanism was introduced after the 2024 Peace Matunda review showed that manual Clonezilla recovery was too complex for local operators.

It was then applied at Nkoarisambu and Peace Matunda in 2024.

## Known behavior at Nkoarisambu

- The ordinary home-directory state is replaced with a clean copy after reboot.
- Files stored inside that reset area are lost.
- `Downloads` and `Documents` are mounted from a separate persistent partition and survive the reset.
- `share` is a separate network mount that depends on the local server.
- In July 2026, `share` was inactive because the local server was not operational.

The presence of persistent mounts means the mechanism does not delete all user files. Its boundary, however, was not clearly visible or documented for teachers.

## Operational consequence

Teachers learned through experience which locations survived reboot. Informal handover carried that knowledge between staff, and some of it was lost as teachers changed. The approximately 6 GB persistent partition became too small for accumulated teaching material. Vitali later identified the small size as a configuration mistake.

On 2026-07-26, the team backed up the persistent files from all nine working Nkoarisambu clients, reflashed the clients, resized the persistent partition to approximately 20 GB, and restored the files.

## Missing technical record

- exact systemd unit;
- reset script source;
- clean-home source path;
- mount ordering and failure behavior;
- ownership and permission handling;
- logging;
- behavior when the persistent partition is unavailable.

## Field consequences

See:

- [`../../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md`](../../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md)
- [`../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../../ujima-fieldbook/field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../../ujima-fieldbook/field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
