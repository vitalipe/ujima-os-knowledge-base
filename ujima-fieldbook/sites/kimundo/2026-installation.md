---
type: deployment
site: kimundo
date: 2026-09
status: provisional
ujimaos: true
last_updated: 2026-09-30
---

# Kimundo 2026 Installation

This page describes the room as it stood at the soft opening on 2026-09-18. The dated evidence, including the sequence of the installation and what early users did, is in the [installation field note](../../field-notes/2026/2026-09-04-kimundo-installation.md).

## The room

- Next door to the local municipality office, in the village center
- Roughly 2 by 3 metres, by Vitali's estimate
- Previously used as a lecture room and for town-hall gatherings
- Eight workstations. The team had wanted 10, but the room is too small.

## Users

The room is open to the public. It is not tied to a school or a class.

Before the opening, about four to six people invited by the team used the machines.

## Hardware

| Item | Detail |
|---|---|
| Computers | 8 Raspberry Pi 500, each with 8 GB of memory |
| SD cards | 32 GB official Raspberry Pi cards, supplied with the Raspberry Pi 500 |
| Power supplies | Official Raspberry Pi power supplies, carried from Israel by Dani |
| Monitors | 8 ThinkVision S24i-30, 23.8-inch |
| Display connection | HDMI-to-micro-HDMI adapters and standard HDMI cables |
| Mice | Generic wireless Logitech mice, each with a USB receiver |
| Router | OpenWrt One, carried from Israel |
| Internet | 4G antenna supplied free with the Airtel plan |
| UPS | BX1200MI-MS |
| Furniture | Desks and chairs provided by the community |

The community also added the outlets. The electrical work was done by local volunteers.

## Software and content

- UjimaOS v0.5.2, release build
- The room has its own circle key.
- No applications are installed beyond the set included in UjimaOS.
- There is no local content library. Content comes from the internet and from the included applications.

Version history:

| Period | Version | Build |
|---|---|---|
| From 2026-09-04 to 2026-09-07 | v0.4.0 | Development |
| From 2026-09-13 | v0.5.0 | Development |
| From 2026-09-17 | v0.5.2 | Release |

How each change was made is in the [2026 installs and upgrades record](../../../ujima-technical/operations/2026-field-installs-and-upgrades.md).

## Power and connectivity

- Everything in the room is plugged into the UPS.
- In a test, the UPS kept the room running for about 15 minutes.
- The UPS is not connected to the machines through NUT (Network UPS Tools). The machines cannot detect a power cut or shut down in response.
- The workstations use Wi-Fi only.
- The router applies SQM, a traffic-shaping method that keeps a shared connection responsive.
- Observed speed: 10 to 20 Mbps, measured with fast.com and a few large downloads.

The UPS is partly a test. The team wants to learn whether a UPS is needed and how large it should be. See [Power Quality Varies Within One Village](../../findings/power-quality-varies-within-one-village.md).

## Operating model

- The room is open during the day, every day, and locked at night.
- The key is usually with the person who works in the office next door.
- The admin USB stick that opens the Console is kept in that office. Stewart explained the stick and the Console to the person who works there.
- The room has no dedicated supervisor.
- The room opened without an official announcement. The team plans to announce it one to two months after the opening.

## Local support

Three team members are close at hand. Kobi lives very close by, and Godson and Stewart live in the village.

## Costs and payment

- The team pays for the internet connection. Six months are prepaid.
- The intention is that the community maintains the room afterwards. What happens after the prepaid period is not decided.

| Item | Quantity | Unit price | Approximate USD per unit |
|---|---:|---:|---:|
| Raspberry Pi 500, with SD card | 8 | 380 NIS | 120 |
| ThinkVision S24i-30 monitor | 8 | 400,000 TZS | 150 |
| BX1200MI-MS UPS | 1 | 400,000 TZS | 150 |
| OpenWrt One router | 1 | Manufacturer's list price | |
| 4G antenna | 1 | Free with the Airtel plan | 0 |
| Airtel unlimited internet | per month | 110,000 TZS | 40 |

The computers, monitors, and UPS add up to about USD 2,300. This is not the full cost of the room. It excludes the router, power supplies, mice, adapters, cables, and transport. The community contributed the furniture, the outlets, and the electrical work.

Sources and notes for each price are in the [2026 region notes](../../region/2026-general-notes.md).

## What changed from the plan

Compared with the [plan recorded on 2026-07-21](2026-plan.md):

- The team had acquired 12 computers. Eight were installed, because of the size of the room. The four Raspberry Pi 5 boards were not used here. They serve as the team's development machines, and three of them ran the [demonstration at Nkoarisambu](../../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md).
- The target was late August. The equipment was installed from 2026-09-04, and the room opened on 2026-09-18.
- A local content library was intended but was not installed.

## Not yet decided

- Who pays for internet after the prepaid six months
- Who is responsible for maintenance in the long term
- How local content will be stored and served

## Evidence

- [`../../field-notes/2026/2026-09-04-kimundo-installation.md`](../../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../../region/2026-general-notes.md`](../../region/2026-general-notes.md)
