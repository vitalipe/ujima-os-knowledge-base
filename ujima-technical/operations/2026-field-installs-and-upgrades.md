---
type: technical-record
status: provisional
checked_against: v0.5.2
last_updated: 2026-09-30
---

# 2026 Field Installs and Upgrades

This page records how UjimaOS was installed and upgraded in the field in 2026. It is a record of what was done, not a procedure. No procedure for local operators exists yet.

The account comes from Vitali, who carried out the installations. Stewart worked with him at Nkoarisambu. Statements about what each release can do were checked against the [changelog at v0.5.2](https://github.com/vitalipe/ujima-os/blob/v0.5.2/CHANGELOG.md).

## Releases used

| Version | Build used | Where | When | How it was installed |
|---|---|---|---|---|
| v0.4.0 | Development | Kimundo, 8 machines | 2026-09-04 to 2026-09-07 | Blank install |
| Main line at the time, referred to as 0.4 | Development | Demonstration at Nkoarisambu, on 3 of the team's test boards | 2026-09-06 | Blank install |
| v0.5.0 | Development | Nkoarisambu lab, 9 machines | 2026-09-13 | Blank install onto the lab's existing SD cards |
| v0.5.0 | Development | Kimundo, 8 machines | 2026-09-13 | Blank install |
| v0.5.2 | Release | Kimundo, 8 machines | 2026-09-17 | Pack written into the free slot of each SD card |

v0.4.0 was tagged on 2026-08-25, v0.5.0 on 2026-09-13, and v0.5.2 on 2026-09-17. Both v0.5.0 and v0.5.2 were installed in the field on the day they were tagged.

State on 2026-09-18: Kimundo runs the v0.5.2 release build. Nkoarisambu runs the v0.5.0 development build.

## Tools

Every installation used the standard UjimaOS command-line tools, with a custom circle key for the site.

UjimaOS has no installer yet.

## Methods

### Blank install

A blank install wipes the card and writes the full disk layout and the system.

- The first installation at Kimundo, of v0.4.0, took about 15 minutes per card.
- The later installs took about 10 to 15 minutes per card.
- The move from v0.4.0 to v0.5.0 was also a blank install. v0.5.0 changed the disk layout: each slot now has its own settings partition, and the journal has a partition of its own. The changelog states that disks installed with the old layout must be re-installed.

### Writing a pack into the free slot

The move from v0.5.0 to v0.5.2 at Kimundo did not wipe the cards. Vitali used the SD card reader of his laptop to write the v0.5.2 pack into the free slot of each card.

No machine failed its trial boot. Vitali had tested this update path extensively.

### Methods that exist but were not used in the field

- **Upgrade by the machine itself.** From v0.5.0 a machine can install a pack into its other slot through the `ujimactl` tool.
- **Upgrade from a USB stick.** v0.5.2 added an Update page to the Console. It installs a pack from a USB stick into the other slot and starts the new version behind a screen that asks whether to keep it or go back.

## SD cards

All cards in use are 32 GB.

- The Kimundo machines use the official Raspberry Pi SD cards that were supplied with the Raspberry Pi 500.
- The Nkoarisambu machines use the lab's existing cards.

## Applications

No applications have been installed at either site beyond the set included in UjimaOS.

## Build types

A development build is made for the team's own testing. A release build is meant for deployed rooms.

Vitali used development builds in the field because he wanted access to the machines while the system was new. Kimundo was moved to a release build before it opened. Nkoarisambu still runs a development build. Stewart will upgrade it to the release build of v0.5.2 or to the upcoming v0.6.0.

## Circle keys

Each site has its own circle key, set at installation. A machine at Kimundo and a machine at Nkoarisambu do not belong to the same circle.

## Relation to decision 0001

[Decision 0001](../../ujima-product/decisions/0001-rollback-is-for-machines.md) reserves rollback for automatic machine recovery, and its validation plan calls for recording automatic rollback events once the admin panel ships.

- The Kimundo update is the first field evidence for the A/B model. No machine failed its trial boot.
- No recording of rollback events was found in the v0.5.2 source or changelog. The validation plan has not started.

## Next steps to record

- The upgrade of the Nkoarisambu lab by Stewart. It will be the first UjimaOS upgrade carried out by someone other than Vitali.
- The first upgrade by a machine itself, and the first upgrade from a USB stick.

## Evidence

- [Kimundo installation note](../../ujima-fieldbook/field-notes/2026/2026-09-04-kimundo-installation.md)
- [Nkoarisambu installation note](../../ujima-fieldbook/field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md)
- [Nkoarisambu demonstration note](../../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md)
