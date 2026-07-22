---
type: technical-history
status: incomplete
last_updated: 2026-07-21
---

# Boot-Time Home-Directory Reset

## Purpose

Replace a damaged or modified user environment with a known clean home directory during boot.

## Historical use

The mechanism was introduced after the 2024 Peace Matunda review showed that manual Clonezilla recovery was too complex for local operators.

It was then applied at Nkoarisambu and Peace Matunda (2024).

## Known behaviour

- Existing home-directory contents are deleted.
- A clean home directory is copied into place.
- Files stored inside the reset area are lost.

## Missing technical record

Add:

- exact systemd unit,
- script source,
- clean-home source path,
- ownership and permission handling,
- failure behaviour,
- logging,

## Field consequences

See [`../../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md`](../../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md).
