---
type: site-review
site: peace-matunda
date: 2024-07
status: historical
last_updated: 2026-07-21
---

# Peace Matunda 2024 Review

## Observed condition

- The room and computers had accumulated substantial dust.
- Staff did not understand the level of risk dust presented to the computers.
- Most wired keyboards were in poor condition.
- Cable exposure and use by younger children contributed to peripheral damage.
- Only 2 of the 10 computers were working at the start of the review.
- Students had changed or deleted parts of the software environment.

## Recovery failure

The Clonezilla recovery process was too complex for nontechnical staff to operate reliably. Providing a USB drive and instructional video did not create a practical maintenance system.

## Physical installation lesson

Cable management was difficult because:

- suitable equipment was hard to find locally in Arusha,
- the team spent several hours searching for cable-management supplies,
- and the installation team had limited physical deployment experience.

## Changes made

- Replaced wired keyboards and mice with wireless USB peripherals.
- Added a systemd boot script that deletes the existing home directory and copies a clean home directory on startup.
- Added a dedicated Raspberry Pi 5 local content server using a 512 GB SD card.

The reset script reduced the ability of users to leave the desktop in a broken state, but later evidence from Nkoarisambu showed that this model can also cause file loss and confusion.

## Related findings

- [`../../findings/physical-layer-is-part-of-the-product.md`](../../findings/physical-layer-is-part-of-the-product.md)
- [`../../findings/automatic-reset-protects-stability-but-can-destroy-work.md`](../../findings/automatic-reset-protects-stability-but-can-destroy-work.md)

## Related media

- [`../../media/2024/peace-matunda/`](../../media/2024/peace-matunda/)
