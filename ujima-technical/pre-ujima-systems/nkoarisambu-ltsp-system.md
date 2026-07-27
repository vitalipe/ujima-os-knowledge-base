---
type: technical-history
status: incomplete
last_updated: 2026-07-27
---

# Nkoarisambu LTSP System

This is an incomplete black-box record of the pre-UjimaOS Reneal LTSP system at Nkoarisambu Secondary School. The UjimaOS team did not install or operate this system.

## Known client layout

- The room contains exactly 20 older laptop workstations.
- Clients use wired Ethernet and depend on the LTSP environment to reach a login screen.
- On 2026-07-24, 18 clients powered on and reached the login screen.
- One client did not establish an Ethernet link when tested with several known-good cables.
- One client did not power on.
- Several laptop keyboards had visibly missing or damaged keys, but the number was not counted.
- At least two Ethernet cable plugs did not latch securely.

The 2026-07-24 check did not validate applications, storage, peripherals, or complete operation on each client.

## Account behavior

A teacher logged into one client using a numbered account corresponding to the workstation number. The teacher stated that students do not have personal accounts and use numbered workstation accounts instead.

This conflicts with the unclear account description recorded on 2026-07-22. Vitali believes he most likely misunderstood the earlier explanation. In either case, numbered workstation accounts are the observed normal workflow and personal accounts are not widely used.

The exact account database, naming convention, permissions, and session-persistence behavior remain unknown.

## Content

An offline web portal is a prominent content interface. Vitali thought it appeared visually similar to content copied by the UjimaOS team with permission in 2024, but its version and provenance were not technically verified.

## Server observations

- The server displayed an unspecified error or warning indicator.
- A teacher present during the visit did not have administrative access.
- The boot menu included the exact labels `main system` and `main systen (disk2)`, plus several recovery options.
- Vitali inferred a multi-disk boot arrangement from the labels, but the disks were not physically inspected.
- One restart attempt ended at a blank black screen.
- A subsequent restart completed successfully.
- The teacher described the additional restart as "normal".

No server configuration, logs, storage, services, or failure state were inspected.

## Connectivity

- The client network uses wired Ethernet.
- A portable Airtel cellular router was connected to the server by Ethernet.
- The teacher reported that this router did not provide internet.
- The teacher also had a separate personal Airtel portable Wi-Fi router at the desk.

Internet access and network topology were not tested on 2026-07-24.

## Missing technical details

- LTSP version and configuration
- Server operating-system and package state
- Meaning of the visible warning or error
- Bootloader, disk, and recovery layout
- Cause of the intermittent startup behavior
- Network topology, addressing, and internet gateway configuration
- Account database and normal authentication workflow
- Client hardware inventory and complete condition
- Offline portal version and content provenance

## Evidence

- [`../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../../ujima-fieldbook/field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md`](../../ujima-fieldbook/field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md)
