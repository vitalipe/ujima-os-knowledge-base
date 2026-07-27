---
date: 2026-07-20
site: nkoarisambu
type: field-visit
status: provisional
participants:
  - Alex
  - Jacob
last_updated: 2026-07-27
---

# Nkoarisambu First Return Visit After Two Years

## Context

This was the first visit to the Nkoarisambu installation since 2024.

People consulted:

- Alex, school principal
- Jacob, principal's aide

No students were present. Most workstations were personally tested at a basic level, but there was not enough time for deep checks.

## Direct observations

- All 10 Raspberry Pi workstations appeared to boot and operate.
- One workstation lacked an HDMI adapter.
- The original local Raspberry Pi content and SMB server was not operational.
- A newer Windows computer was present.
- Wireless keyboards and mice were in use.
- Several peripherals had been replaced over time.

## Reported by school staff

- Large 24-inch monitors are valued because two or three students can work around one machine.
- Wireless keyboards and mice were a significant improvement.
- Headphones are adequate; speakers would also be useful.
- The school has an unlimited mobile-data plan.
- Internet is unavailable because of equipment problems and poor reception.
- When the connection is shared across 10 computers, it is effectively unusable for normal browsing.
- Office software is important.
- The software actually used is mainly the video player, LibreOffice, and browser.
- Teachers have difficulty opening some documents in LibreOffice.
- Teachers reported that files saved in the ordinary reset area disappeared after reboot and interpreted the loss as their own mistake rather than a system problem. A later inspection established that `Downloads` and `Documents` are mounted from a separate persistent partition and are not part of the reset area.
- Teachers distribute activities and videos with a USB drive, visiting each workstation one by one.
- The room is used heavily, mainly in a library-like open-access mode and during otherwise unstructured time.
- Stability is more important than comfort or additional features.

## School adaptations

After the original server failed, the school purchased a Windows computer and attempted to configure local file sharing. The school also replaced batteries and damaged keyboards and headphones.

These actions indicate that the room has practical value to the school and that file distribution is a real need.

## Requests

The school asked the team to:

- assist with software in the Raspberry Pi lab,
- restore or add internet access,
- and inspect two broken older laptops in the LTSP room.

The team agreed to inspect the LTSP machines.

## Planned classroom observations

One session in the Raspberry Pi room and one session in the LTSP room were planned for the following day. A regional power outage beginning early in the morning prevented the sessions.

## Interpretation

The Raspberry Pi room currently appears stronger as an independent, open-access computer room than as a structured classroom platform.

This is not yet validated through classroom observation. The room was never designed around coordinated lesson control, and the large monitors may account for a substantial part of its perceived advantage over the older laptops in the LTSP room.

The lack of complaints should not be interpreted as absence of workflow problems. Staff tolerate the USB copying process and file-loss confusion because a functioning computer room is already considered highly valuable.

## Unknowns

- Exact failure mode of the original content server
- Detailed condition of storage and operating-system media on each client
- Which document formats fail in LibreOffice
- Actual classroom workflow with students present
- Actual LTSP monitoring features used by teachers
- Whether the Windows computer successfully provides any file-server role

## Immediate actions under consideration

- Restore simple shared file distribution.
- Diagnose the original server.
- Fix document-opening workflows.
- Inspect internet equipment and reception constraints.
- Attend and document classroom sessions.

## Later evidence

The 2026-07-22 visit directly observed classroom use and clarified the reset and persistence model. See [`2026-07-22-nkoarisambu-classroom-observation.md`](2026-07-22-nkoarisambu-classroom-observation.md).

A deeper inspection on 2026-07-26 corrected the initial impression that all 10 clients were operational. Nine were confirmed operational; the tenth did not boot when tested with known-good display and power connections. See [`2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md).
