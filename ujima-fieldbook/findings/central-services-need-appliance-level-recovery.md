---
type: finding
status: provisional
confidence: medium
last_updated: 2026-07-27
---

# Central Services Need Appliance-Level Recovery

## Finding

A valuable local service can become a silent single point of failure when local staff cannot determine its health, ownership, or recovery path.

## Evidence

- The Nkoarisambu Raspberry Pi clients remained usable after the original separate content and file server stopped operating.
- The inactive server removed Kiwix content, video storage, internet gateway functions, and the `share` network mount.
- Teachers now distribute files to Raspberry Pi workstations one at a time with USB storage.
- The school purchased a Windows computer and attempted to recreate file sharing, but its current role is unknown.
- Staff reported that the central LTSP server sometimes fails, but the reason, frequency, recovery process, and operational impact were not established.
- On 2026-07-24, one LTSP server restart ended at a blank black screen and a subsequent restart succeeded. The server also displayed an unspecified warning or error that could not be inspected without administrative access.
- On 2026-07-26, the Raspberry Pi content server was found without an SD card, its original 1 TB USB content drive produced I/O errors and could not be recovered, and the room's Wi-Fi router tested successfully.

## What this does not establish

The evidence does not establish one failure mode for either server, show that the warning caused the startup behavior, or show that all central servers or LTSP systems inevitably fail.

## Product implication

A future local service should expose obvious health and ownership, recover cleanly after interruption, and have a replacement or restoration path suitable for local operators.

## Evidence links

- [`../sites/nkoarisambu/2024-installation.md`](../sites/nkoarisambu/2024-installation.md)
- [`../sites/nkoarisambu/2026-current-condition.md`](../sites/nkoarisambu/2026-current-condition.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md`](../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md)
- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
