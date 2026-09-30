---
date: 2026-09-06
date_basis: Vitali is fairly sure it was the Sunday
site: nkoarisambu
type: field-visit
status: provisional
participants:
  - Vitali
  - Stewart
  - Godson
  - Dani
  - Alex
last_updated: 2026-09-30
---

# Nkoarisambu UjimaOS Demonstration

## Context

The team demonstrated UjimaOS to Alex and several teachers at Nkoarisambu Secondary School. This was the demonstration promised during the [lab repair visit on 2026-07-26](2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md), when the team expected to return within one or two weeks. It took place six weeks later.

The original plan was to finish the Kimundo lab first and use it as the demonstration, and then move on to the school. The outages in August changed the order. During that time Vitali worked on the administration features released in v0.4.0.

## Date

The demonstration took place on a weekend. Vitali is fairly sure that it was Sunday, 2026-09-06.

The same days overlap with the [equipment installation at Kimundo](2026-09-04-kimundo-installation.md). Both happened between 2026-09-04 and 2026-09-07.

This note was written on 2026-09-29 from Vitali's recollection and one photograph.

## People present

- **Team:** Vitali, Stewart, Godson, and Dani.
- **School:** Alex, the computer teacher, and two or three other teachers.
- **Also present:** a friend of the team, who is not part of the project.

## Setup

- The demonstration ran on three of the team's own Raspberry Pi 5 boards, configured as one demo circle. They are the team's test machines.
- The boards ran a development build made from the main line of the code as it stood at the time. Vitali refers to it as version 0.4.
- The school's own machines were not part of the demonstration. They ran Ubuntu until their cards were re-flashed on [2026-09-13](2026-09-13-nkoarisambu-ujimaos-installation.md).

## Reactions

Reported by Vitali. No statements were recorded word for word, and this note contains no quotations.

- The school staff liked the remote administration in the Console's Circle app.
- Focus mode drew the strongest reaction. It holds a machine on one application that fills the screen.

The team told the teachers that it wants to develop this part of the system from their feedback.

## Gaps the team observed

The team saw two major missing features during the demonstration:

1. **Removable media.** The demonstrated version had no support for users' USB drives. Teachers at this school distribute material by USB drive. Support was added in v0.5.0.
2. **A simpler file manager.** The demonstrated version used PCManFM, adapted to do things it was not designed for. v0.5.0 replaced it with UjimaOS's own Files app.

## Requests

The teachers asked for three smaller features:

1. **Synchronized video playback:** show the same video file on every monitor, with sound from one computer only. Each machine would play the file locally.
2. **File sharing** between machines.
3. **Updated local content.**

According to Vitali, the existing LTSP room shows video on every screen by mirroring one screen, which works poorly. That matches the lag and tearing [observed on 2026-07-22](2026-07-22-nkoarisambu-classroom-observation.md).

## Decision by the school

Reported by Vitali: he explained that UjimaOS is a work in progress. The school staff chose to adopt it and asked for it to be installed on all machines in the lab.

The installation followed on [2026-09-13](2026-09-13-nkoarisambu-ujimaos-installation.md).

## Relation to earlier evidence

In July the teachers asked for whole-class presentation and for easier file distribution. Nobody asked for remote administration by name.

- **Interpretation (Vitali):** focus mode roughly covers the need for whole-class presentation.
- **Interpretation (Vitali):** the teachers would still prefer one large display at the front of the class, as [reported on 2026-07-22](2026-07-22-nkoarisambu-classroom-observation.md). A large display is expensive, so synchronized playback on every monitor is a substitute.
- **Still unsolved:** file sharing, which Vitali considers the biggest gap, and some other use cases.

Vitali tried to add file sharing in v0.5.0 and moved it to v0.6.0.

## Next actions

- Build file sharing, planned for v0.6.0.
- Assess synchronized video playback. See the [product idea](../../../ujima-product/ideas/synchronized-local-video-playback.md).
- Provide updated local content. See the [installation note](2026-09-13-nkoarisambu-ujimaos-installation.md).

## Related media

The photograph has been approved for publication. Vitali states that the people shown gave permission. No children are visible.

![Five adults standing at workstations in the Nkoarisambu computer lab](../../media/2026/nkoarisambu/2026-09-06-ujimaos-demo.jpeg)

*The demonstration in the Raspberry Pi lab. From the right: a friend of the team, Stewart, Vitali, the computer teacher, and Alex.*
