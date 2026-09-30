---
type: requirements
status: provisional
last_updated: 2026-09-30
---

# Field-Derived Requirements

Status lines describe UjimaOS as deployed on 2026-09-29: v0.5.2 at Kimundo and v0.5.0 at Nkoarisambu. A requirement with no status line has not been checked against a deployed release.

## R1 — Restore a known usable state automatically

The system must recover routine user-caused desktop changes without requiring manual re-imaging.

Evidence:

- [`../ujima-fieldbook/sites/peace-matunda/2024-review.md`](../ujima-fieldbook/sites/peace-matunda/2024-review.md)
- [`../ujima-fieldbook/field-notes/2026/2026-07-27-peace-matunda-inspection.md`](../ujima-fieldbook/field-notes/2026/2026-07-27-peace-matunda-inspection.md)

Field result for the pre-UjimaOS approach: at Peace Matunda, two years after the boot-time reset was added, all 10 workstations were working and the locked-down system was holding.

## R2 — Preserve intentional user files through an explicit path

A resettable environment must provide a clearly identified, documented, and adequately sized persistent location. File survival must not depend on hidden mount boundaries or informal staff handover.

Evidence:

- [`../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md`](../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md)
- [`../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../ujima-fieldbook/field-notes/2026/2026-09-04-kimundo-installation.md`](../ujima-fieldbook/field-notes/2026/2026-09-04-kimundo-installation.md)

Status: not validated. Under v0.4.0, a few older users at Kimundo got lost after downloading a file. v0.5.0 replaced the file manager and added USB drives. Whether this solves the problem has not been checked with users.

## R3 — Distribute teacher files without visiting every workstation

A teacher must be able to make an activity, PDF, exam document, or video available across the room without copying it machine by machine.

Evidence:

- [`../ujima-fieldbook/field-notes/2026/2026-07-20-nkoarisambu-first-return.md`](../ujima-fieldbook/field-notes/2026/2026-07-20-nkoarisambu-first-return.md)
- [`../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md`](../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md)

Status: not met. The teachers asked for file sharing again at the September demonstration. Vitali considers it their biggest unmet need. It is planned for v0.6.0.

## R4 — Local services must expose health and recovery

A content or file server must have visible operational status and a recovery path suitable for nontechnical local staff.

Evidence:

- [`../ujima-fieldbook/findings/central-services-need-appliance-level-recovery.md`](../ujima-fieldbook/findings/central-services-need-appliance-level-recovery.md)

Status: not met. No UjimaOS room has a local content or file service yet. How one should be built is an [open question](open-questions.md).

## R5 — Core applications must open common school files reliably

The browser, office suite, and video player require tested, simple workflows because these are the applications reported in actual use.

Evidence:

- [`../ujima-fieldbook/sites/nkoarisambu/2026-current-condition.md`](../ujima-fieldbook/sites/nkoarisambu/2026-current-condition.md)

## R6 — Operate fully without internet

The room must remain useful when a data plan, reception, router, or upstream service is unavailable.

Evidence:

- [`../ujima-fieldbook/findings/connectivity-is-an-operational-system.md`](../ujima-fieldbook/findings/connectivity-is-an-operational-system.md)

Status: partly met. The applications included in UjimaOS work without internet. Kimundo opened without a local content library, and its early users all used the web browser. How useful that room is without a connection has not been observed.

## R7 — Support independent use without requiring an active teacher session

The system must remain suitable for library-like, open-access use. Ordinary account changes must not permanently reserve a shared workstation for one person.

Evidence:

- [`../ujima-fieldbook/findings/open-access-and-structured-classroom-are-different-modes.md`](../ujima-fieldbook/findings/open-access-and-structured-classroom-are-different-modes.md)

## R8 — Make physical deployment diagnosable

Peripherals, stations, and local services should be clearly labelled and simple to associate with the correct workstation.

Peripheral battery state and missing removable receivers should be visible without requiring a detailed desktop inspection.

Evidence:

- [`../ujima-fieldbook/sites/nkoarisambu/2026-current-condition.md`](../ujima-fieldbook/sites/nkoarisambu/2026-current-condition.md)
- [`../ujima-fieldbook/field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../ujima-fieldbook/field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)

## R9 — Recover cleanly from abrupt power loss

Clients and local services must return to a known usable state after an uncontrolled outage. Continuous operation during an outage may require UPS, batteries, or solar, but that is a site-specific infrastructure choice rather than a mandatory baseline for every deployment.

Evidence:

- [`../ujima-fieldbook/sites/peace-matunda/2023-installation.md`](../ujima-fieldbook/sites/peace-matunda/2023-installation.md)
- [`../ujima-fieldbook/sites/nkoarisambu/2024-installation.md`](../ujima-fieldbook/sites/nkoarisambu/2024-installation.md)
- [`../ujima-fieldbook/findings/power-quality-varies-within-one-village.md`](../ujima-fieldbook/findings/power-quality-varies-within-one-village.md)
- [`../ujima-fieldbook/region/2026-general-notes.md`](../ujima-fieldbook/region/2026-general-notes.md)

Status: not validated in the field. UjimaOS runs from a read-only system with separate storage for settings and files, which is designed for this. No observation of a deployed UjimaOS room going through a power cut has been recorded. One of the team's test boards stopped booting during a blackout, and the cause has not been diagnosed.

## R10 — Separate whole-class presentation from workstation collaboration

A teacher should be able to present shared material on one large classroom display while students use individual or shared workstations for interactive activity. Large workstation monitors and a front-of-class presentation display serve different purposes.

Evidence:

- [`../ujima-fieldbook/findings/open-access-and-structured-classroom-are-different-modes.md`](../ujima-fieldbook/findings/open-access-and-structured-classroom-are-different-modes.md)
- [`../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md`](../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md)

Status: not met. UjimaOS does not drive a front-of-class display. Two partial substitutes exist or are proposed. Focus mode, in v0.4.0 and later, holds every machine on one application; Vitali considers that it roughly covers whole-class presentation. [Synchronized video playback](ideas/synchronized-local-video-playback.md) was requested by the teachers and is an idea only. According to Vitali the teachers still prefer a large display, which is expensive.

## R11 — A non-technical person can keep a room running and reach the team

A volunteer or staff member without technical training must be able to maintain and operate an existing UjimaOS room. When they cannot solve a problem, they must have a simple way to contact the team.

Evidence:

- [`../ujima-fieldbook/findings/rooms-are-kept-running-by-whoever-is-present.md`](../ujima-fieldbook/findings/rooms-are-kept-running-by-whoever-is-present.md)
- [`../ujima-fieldbook/field-notes/2026/2026-07-27-peace-matunda-inspection.md`](../ujima-fieldbook/field-notes/2026/2026-07-27-peace-matunda-inspection.md)

Status: not met. The requirement was stated by Vitali after the Peace Matunda inspection. No documentation for local operators exists in this knowledge base or in the code repository, and no way of contacting the team has been defined for the people who look after a room. In practice, contact has gone through personal messages to team members. The requirement overlaps with the principle of [recovery without technical staff](principles.md).
