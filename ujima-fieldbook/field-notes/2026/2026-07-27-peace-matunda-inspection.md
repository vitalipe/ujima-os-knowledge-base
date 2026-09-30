---
date: 2026-07-27
site: peace-matunda
type: field-visit
status: provisional
participants:
  - Vitali
last_updated: 2026-09-30
---

# Peace Matunda Inspection

## Context

Vitali visited the pre-UjimaOS computer room at Peace Matunda on 2026-07-27, alone. This was the first inspection of the site during the 2026 field work. It took place three days before the first announced outage window in the area. See the [2026 region notes](../../region/2026-general-notes.md).

The visit is dated from the photographs, which were taken between 12:44 and 14:05. This note was written on 2026-09-29 from Vitali's recollection and the photographs.

## Tests performed

Vitali powered on the workstations, opened applications, checked the system logs, and checked the boot-time reset.

The printer was not checked.

## Direct observations

- All 10 Intel NUC workstations were working.
- Nine of the 10 monitors were working.
- The locked-down Ubuntu system was holding, and the software was in good condition.
- Most keyboards were wired. In 2024 the team had replaced the wired keyboards and mice with wireless ones.
- The NUCs are mounted on the back of the monitors. The mounts still hold, but some monitor stands are shaky.
- There was dust in the room. It was much better than in 2024, but the room is not really maintained.
- The UPS was unplugged and unused. It showed an error code that the team could not identify.
- The Raspberry Pi 5 content server added in 2024 was not in the room.
- The computer room has no internet connection.
- Mobile internet at the site reached 5 to 10 Mbps on Airtel, measured with fast.com and a few large downloads.

## Reported information

Reported by staff to Vitali. Kobi was also in contact with staff.

- Volunteers maintained the computer room during 2025.
- Most keyboards were changed to wired ones during that period.
- The monitor that does not work was damaged in an accident involving a child about two years before the visit.
- Teachers use the room a lot for office work and class preparation.
- Children use the room on weekends and during computer lessons.

## Actions

- The UPS was past its warranty. The team contacted the seller and left the decision about repairing it with the orphanage manager.
- The team then took the UPS to the Sound and Vision repair lab.

The project does not depend on this UPS. Vitali noted that it might still be useful to the site for general use during blackouts.

## Decision recorded after this visit

Peace Matunda runs on x86 hardware, and UjimaOS currently supports only the Raspberry Pi 5 and Raspberry Pi 500. Shortly after this visit the team decided not to port UjimaOS to x86 yet. Peace Matunda therefore stays on its existing Ubuntu system. See [Platform Support](../../../ujima-technical/architecture/platform-support.md).

## Vitali's interpretations

The following are Vitali's interpretations, not direct field facts:

- Mounting the NUCs on the back of the monitors was a risky idea, even though the mounts have held.
- The content server most likely stopped working, and the volunteers stored it somewhere.
- The missing server is a double lesson. A separate server is a single point of failure. And a room must be very easy for non-technical volunteers to maintain and operate, with a simple way to contact the team when they need help.

## Unknowns

Nobody on the team knows these yet. Each needs a question to staff or another visit.

- Where the content server is, and why it was removed
- Why the keyboards were changed back to wired ones
- What the UPS error code means, and whether the UPS can be repaired
- Whether the printer works

## Related media

All four photographs have been approved for publication. No children are visible.

![Peace Matunda computer room with workstations along the wall](../../media/2026/peace-matunda/2026-07-27-room-overview.jpg)

*The room on 2026-07-27, with workstations running and the printer on the right-hand table.*

![Small computer mounted on the back of a monitor](../../media/2026/peace-matunda/2026-07-27-nuc-mounted-behind-monitor.jpg)

*An Intel NUC mounted on the back of its monitor.*

Further photographs:

- [`2026-07-27-room-wide-view.jpg`](../../media/2026/peace-matunda/2026-07-27-room-wide-view.jpg) — wider view of the room. One adult is visible, a teacher who agreed to be in the photograph.
- [`2026-07-27-ups.jpg`](../../media/2026/peace-matunda/2026-07-27-ups.jpg) — the UPS and its battery pack.
