---
type: finding
status: provisional
confidence: medium
last_updated: 2026-09-30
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
- On 2026-07-27, the Raspberry Pi 5 content server added to Peace Matunda in 2024 was not in the room. All 10 workstations were working.
- As of 2026-09-13, the Nkoarisambu content server had still not been restored.
- The Kimundo lab opened on 2026-09-18 without a local content library, because the storage cards meant for it were not available.

Both content servers the team has installed are now out of service, while the workstations around them kept working. In both cases the team learned of the loss only by visiting.

## What this does not establish

The evidence does not establish one failure mode for either server, show that the warning caused the startup behavior, or show that all central servers or LTSP systems inevitably fail.

It is not known why the Peace Matunda server was removed. Vitali assumes that it failed and that volunteers stored it somewhere.

## Product implication

A future local service should expose obvious health and ownership, recover cleanly after interruption, and have a replacement or restoration path suitable for local operators.

How local content should be stored and served in UjimaOS rooms is undecided. The options under discussion are listed in the [open product questions](../../ujima-product/open-questions.md). The people who keep a room running between team visits are covered in [Rooms Are Kept Running by Whoever Is Present](rooms-are-kept-running-by-whoever-is-present.md).

## Evidence links

- [`../sites/nkoarisambu/2024-installation.md`](../sites/nkoarisambu/2024-installation.md)
- [`../sites/nkoarisambu/2026-current-condition.md`](../sites/nkoarisambu/2026-current-condition.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md`](../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md)
- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
- [`../field-notes/2026/2026-07-27-peace-matunda-inspection.md`](../field-notes/2026/2026-07-27-peace-matunda-inspection.md)
- [`../field-notes/2026/2026-09-04-kimundo-installation.md`](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md`](../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md)
