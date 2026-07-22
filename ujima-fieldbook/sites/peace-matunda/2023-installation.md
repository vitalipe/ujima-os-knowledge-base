---
type: deployment
site: peace-matunda
date: 2023-07
status: historical
ujimaos: false
last_updated: 2026-07-21
---

# Peace Matunda 2023 Installation

## Hardware

- 10 Intel NUC workstations
- Intel Celeron J4005 processors
- 4 GB RAM per workstation
- 24-inch monitors
- USB keyboards and mice
- USB headphones
- Large printer
- High-capacity UPS

## Software and content

- Ubuntu
- Locked-down desktop
- Older games and several educational applications
- Scratch
- Offline Wikipedia through Kiwix Serve
- Khan Academy content through Kiwix Serve

## Local content architecture

The team considered a dedicated server but reversed that decision during the initial 2023 installation. Peace Matunda therefore did **not** receive a dedicated content server at first. A dedicated Raspberry Pi 5 content server was added during the 2024 revisit.

## Infrastructure decisions

Wi-Fi was used to avoid a more complex wired network installation. USB peripherals were selected because they were simple to obtain and deploy.

A large and expensive UPS was included because electricity reliability was considered a major risk in 2023. The installation period coincided with a regional power outage lasting approximately 72 hours.

This was a site- and time-specific decision rather than a general architecture requirement. Vitali did not yet have the field experience, equipment, or available installation time to design a solar system, so the team chose a commercial UPS as the fastest practical resilience measure.

## Recovery model

The original recovery process used:

- a Clonezilla image,
- a recovery USB drive,
- and an instructional video.

The assumption was that local staff could re-image a damaged workstation when necessary.

## Internet experiment

The team tested internet access using aggressive HTTPS proxying and ad blocking. This did not make the available connection practical. Internet remained too slow and expensive for normal use across the room.

## Related media

- [`../../media/2023/peace-matunda/`](../../media/2023/peace-matunda/)
