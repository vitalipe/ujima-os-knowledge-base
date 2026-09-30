---
type: deployment
site: nkoarisambu
date: 2026-09-13
status: provisional
ujimaos: true
last_updated: 2026-09-30
---

# Nkoarisambu 2026 UjimaOS Installation

On 2026-09-13 the Raspberry Pi lab at Nkoarisambu Secondary School moved from Ubuntu to UjimaOS. This page describes the lab as the team left it. The dated evidence is in the [demonstration note](../../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md) and the [installation note](../../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md).

The lab was built in 2024 and ran Ubuntu until this date. The [2024 installation](2024-installation.md) remains a pre-UjimaOS deployment. Only the period from 2026-09-13 is a UjimaOS deployment.

## How the school came to adopt it

- The team demonstrated UjimaOS to Alex and several teachers on 2026-09-06.
- Vitali explained that UjimaOS is a work in progress.
- The school staff chose to adopt it and asked for it on all machines in the lab.

## Machines

| Item | Detail |
|---|---|
| Computers | 9 Raspberry Pi 5, each with 4 GB of memory |
| SD cards | 32 GB, the lab's existing cards |
| Keyboards and mice | Wireless sets; two spare sets on site |
| Tenth station | Not in use. Stewart will add a tenth machine later. |

## Software

- UjimaOS v0.5.0, development build
- The school has its own circle key, separate from Kimundo's.
- Alex holds the admin USB stick.
- No applications are installed beyond the set included in UjimaOS.

Stewart will upgrade the lab to the release build of v0.5.2 or to the upcoming v0.6.0. This is an intention, not a completed step.

## Files and the way back

- The teachers were notified before the re-flash. They back up their own files.
- To the best of Vitali's knowledge, no files were lost.
- The team kept the Ubuntu image. The lab can be returned to Ubuntu by re-flashing the cards.

## Internet

The lab has no internet connection yet. The team will connect it once a content policy exists, because it is a school. The school has a data plan and a budget for the connection.

## Local content

The content server is still not restored. Vitali left a Raspberry Pi with Stewart for it and will send an SD card with local content. Local content is planned for both Nkoarisambu and Kimundo after the next UjimaOS version.

## What the teachers asked for

At the demonstration the teachers asked for synchronized video playback, file sharing between machines, and updated local content. None of these is available in v0.5.0. File sharing is planned for v0.6.0.

## Point to validate

In July, school staff said that stability matters more than comfort or additional features. The lab now runs a development build of a system that is still changing quickly. Whether the school's choice holds up in daily teaching should be checked with the teachers.

## Unknowns

Nobody on the team knows these yet. Each needs observation of the lab in use.

- How the teachers use the lab now that it runs UjimaOS
- Whether the Circle app and focus mode are used in lessons

## Evidence

- [`../../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md`](../../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md)
- [`../../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md`](../../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md)
- [`../../../ujima-technical/operations/2026-field-installs-and-upgrades.md`](../../../ujima-technical/operations/2026-field-installs-and-upgrades.md)
