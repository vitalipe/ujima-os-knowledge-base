---
date: 2026-09-04
period: 2026-08-11 to 2026-09-18
site: kimundo
type: field-visit
status: provisional
participants:
  - Vitali
  - Godson
  - Stewart
  - Dani
last_updated: 2026-09-30
---

# Kimundo Public Computer Lab Installation

## Context

The Kimundo Public Computer Lab is the project planned earlier in 2026 as the community digital library. It is an open public-access room and the first UjimaOS deployment.

This note covers the whole installation, from the empty room on 2026-08-11 to the soft opening on 2026-09-18. The file is dated by the first day of equipment installation. The stable description of the room is on the [Kimundo installation page](../../sites/kimundo/2026-installation.md).

Vitali, Godson, Stewart, and Dani worked on the installation. The note was written on 2026-09-29 from Vitali's recollection, the photographs, and one video.

## Sequence

| Date | Event | Basis |
|---|---|---|
| 2026-08-11 | The room had wooden desks along the walls and no equipment. | Video |
| During August | The community added outlets to the room and provided the desks and chairs. | Reported by Vitali |
| 2026-08-25 | The monitors were delivered by car and placed in the room. | Photographs |
| 2026-09-03 | Godson carried out cable work. | Photograph |
| 2026-09-04 to 2026-09-07 | The equipment was installed. The machines ran a development build of UjimaOS v0.4.0. | Reported by Vitali |
| 2026-09-13 | The machines were moved to a development build of v0.5.0. Godson made wiring fixes. | Reported by Vitali |
| 2026-09-17 | The release build of v0.5.2 was installed. | Reported by Vitali |
| 2026-09-18 | The room opened to the public without an official announcement. | Reported by Vitali |

Vitali describes the room as taking three to four days to set up.

The team had wanted to build the room earlier. Adding outlets took time, and most of the outages in the area fell in early August. See the [2026 region notes](../../region/2026-general-notes.md).

## Direct observations

### The room

- The room is next door to the local municipality office, in the village center.
- It measures roughly 2 by 3 metres, by Vitali's estimate.
- It holds eight workstations. The team had wanted 10, but the room is too small.
- Desks stand along the walls, with benches in the middle of the room.
- Lights flicker frequently in this part of the village.

### Installation work

- Most of the physical work was cabling, done by Godson.
- The electrical work was done by local volunteers.
- UjimaOS has no installer yet. Vitali wrote v0.4.0 to each SD card with the standard UjimaOS command-line tools, which took about 15 minutes per card. The later installs took about 10 to 15 minutes per card.
- The cards are the 32 GB official Raspberry Pi SD cards that came with the Raspberry Pi 500.
- The power supplies are official Raspberry Pi power supplies that Dani carried from Israel.
- Moving from v0.4.0 to v0.5.0 required a blank install, because v0.5.0 changed the disk layout.
- Moving from v0.5.0 to v0.5.2 did not. Vitali wrote the new version into the free slot of each card, using the SD card reader of his laptop.
- No machine failed its trial boot.
- With everything in the room plugged into the UPS, it kept the room running for about 15 minutes.

Technical detail is in the [2026 installs and upgrades record](../../../ujima-technical/operations/2026-field-installs-and-upgrades.md).

### Early users

Vitali saw the following himself. The observations come from before the opening, when the machines ran v0.4.0. The users were people the team had met and invited.

- About four to six people used the machines, at different times.
- Users had no difficulty with the small keyboard of the Raspberry Pi 500.
- A few users found UjimaOS intuitive.
- A few older users got lost with files. They downloaded a PDF and then tried to open it.
- All of them used the web browser.

Vitali did not have time to talk with users at length. This is informal observation of a small group, not a usability test.

## Reported information

Reported by Vitali:

- The room was previously used as a lecture room and for town-hall gatherings.
- The community was very helpful. It provided the desks and chairs within a few days and added the outlets.
- The room is open during the day, every day, and locked at night. The key is usually with the person who works in the office next door.
- Stewart explained the admin USB stick and the Console to that person. The stick is kept in the office.
- Kobi lives very close by. Godson and Stewart live in the village.
- More than half of the team is local.

## Decisions

- **Internet payment:** the team decided to pay for the room's internet. Six months are prepaid. The intention is that the community maintains the room afterwards. What happens after the prepaid period is not decided.
- **Announcement:** the team plans to announce the room officially one to two months after the soft opening.
- **UPS:** the room has a UPS, unlike the 2024 Nkoarisambu installation. There are two reasons. This part of the village has more power trouble than the upper area. And the team wants to learn whether a UPS is needed at all, and how large it should be.
- **Power supplies:** the team decided to bring official power supplies from abroad instead of buying locally. See [Power Quality Varies Within One Village](../../findings/power-quality-varies-within-one-village.md).
- **Local content:** the room opened without a local content library. The two 512 GB SD cards meant for it had been left at home, and no replacement was found in Arusha at an acceptable price. Local content is planned for both Kimundo and Nkoarisambu after the next UjimaOS version.

The UPS comparison has no measurement plan yet. According to Vitali, nobody on the team has electrical expertise.

## Vitali's interpretations

The following are Vitali's interpretations, not direct field facts:

- The USB admin token is very intuitive, and the single place for configuration in the Console was very easy to explain.
- This room will probably make little use of remote management.
- Since everyone used the browser, a full-screen browser with a file manager might be enough for this kind of room. See the [product idea](../../../ujima-product/ideas/browser-kiosk-and-files-mode.md).
- The most valuable improvement for these users would be access to AI with personal state that persists between visits. See the [product idea](../../../ujima-product/ideas/ai-access-with-persistent-personal-state.md).
- The internet connection in this community is solid and usable as of 2026, but an unlimited package is still very expensive for local residents.
- The location is ideal, because it is in the village center.

## Unknowns

Nobody on the team knows these yet. Each needs observation of the room in use.

- Whether the new Files app in v0.5.0 removes the confusion seen with downloaded files
- How useful the room is when the internet connection is down

## Next actions

- Check with older users whether the v0.5.0 Files app solves the problem with downloaded files.
- Decide how local content will be stored and served. See [open product questions](../../../ujima-product/open-questions.md).
- Send the two 512 GB SD cards with someone travelling to the area. No date is set.
- Connect the UPS through NUT (Network UPS Tools), so that the machines can react to a power cut. This was not done during the installation.
- Photograph the finished room. No photograph of the completed installation exists yet.

## Related media

All five items have been approved for publication. No children are visible.

![Wooden desks along two walls with monitors placed on them](../../media/2026/kimundo/2026-08-25-room-before-electrical-work-1.jpg)

*The room on 2026-08-25, with monitors placed and the electrical work not yet done.*

![A team member crouching by a desk during cable installation](../../media/2026/kimundo/2026-09-03-cable-installation.jpg)

*Godson installing cables on 2026-09-03.*

Further media:

- [`2026-08-11-room-before-installation.mp4`](../../media/2026/kimundo/2026-08-11-room-before-installation.mp4) — the room before any equipment arrived. 18 seconds, no sound, no people visible.
- [`2026-08-25-monitor-delivery.jpg`](../../media/2026/kimundo/2026-08-25-monitor-delivery.jpg) — boxed monitors and other boxed equipment in the back of a car.
- [`2026-08-25-room-before-electrical-work-2.jpg`](../../media/2026/kimundo/2026-08-25-room-before-electrical-work-2.jpg) — a second view of the room on the same day.
