---
date: 2026-09-13
site: nkoarisambu
type: field-visit
status: provisional
participants:
  - Vitali
  - Stewart
last_updated: 2026-09-30
---

# Nkoarisambu UjimaOS Installation

## Context

On 2026-09-13 Vitali and Stewart installed UjimaOS v0.5.0 on the machines in the Raspberry Pi lab at Nkoarisambu Secondary School. The school had asked for the installation after the [demonstration](2026-09-06-nkoarisambu-ujimaos-demo.md) a week earlier.

This is the second UjimaOS deployment, after [Kimundo](2026-09-04-kimundo-installation.md). The lab itself dates from 2024 and ran Ubuntu until this day. The 2024 installation remains a pre-UjimaOS deployment.

v0.5.0 was released on the morning of the same day. The photographs of the lab running it were taken at about 14:30. Vitali did not demonstrate v0.5.0 to the school. It was installed only.

This note was written on 2026-09-29 from Vitali's recollection, three photographs, and two videos.

## What was done

- The lab's existing SD cards, of 32 GB, were re-flashed with a development build of UjimaOS v0.5.0. This was a blank install and took about 10 to 15 minutes per card.
- Nine machines were installed.
- The school received its own circle key, separate from Kimundo's.
- The admin USB stick was given to Alex.
- The team supplied two new keyboard-and-mouse sets. The school had also found the sets that were missing in July, so it now has two spare sets.

## Files and the way back

- The teachers were notified before the re-flash. They back up their own files.
- To the best of Vitali's knowledge, no files were lost.
- The team kept the Ubuntu image. The lab can be returned to Ubuntu by re-flashing the cards.

## Direct observations

From the photographs and videos:

- The lab's workstations show the UjimaOS home screen.
- The Circle app on one workstation shows that machine and eight others.
- One video shows other workstations displaying a locked screen while the Circle app is open.
- The workstation in the close-up photograph is named `pi-1`. Its home screen groups applications under Learn, Explore, Office, Create, and Code.

## State at departure

- The lab runs UjimaOS v0.5.0, development build, on nine machines with 4 GB of memory each.
- No applications are installed beyond the set included in UjimaOS.
- The lab has no internet connection yet.
- The content server is still not restored. Vitali left a Raspberry Pi with Stewart for it.
- The tenth Raspberry Pi, taken for diagnosis in July, has not been repaired.

## Decisions and intentions

- **Internet:** the team will connect the lab once a content policy exists, because it is a school. The school has a data plan and a budget for the connection.
- **Tenth machine:** Stewart will add a tenth machine later.
- **Upgrade:** Stewart will upgrade the lab to the release build of v0.5.2 or to the upcoming v0.6.0.
- **Local content:** Vitali will send an SD card with local content for the content server. It will travel with someone the team knows who is going to the area. No date is set.
- **Local content design:** local content is planned for both Nkoarisambu and Kimundo after the next UjimaOS version. How it will be stored and served is not decided. See [open product questions](../../../ujima-product/open-questions.md).

## Point to validate

In July, school staff said that stability matters more than comfort or additional features. The lab now runs a development build of a system that is still changing quickly. The school chose this after being told that UjimaOS is a work in progress.

Whether that choice holds up in daily teaching should be checked with the teachers. See [User Silence Does Not Validate a Design](../../findings/user-silence-does-not-validate-design.md).

## Unknowns

Nobody on the team knows these yet. Each needs observation of the lab in use.

- How the teachers use the lab now that it runs UjimaOS
- Whether the Circle app and focus mode are used in lessons

## Related media

All five items have been approved for publication. No people are visible in any of them. Location metadata was removed from both videos.

![A workstation showing the UjimaOS home screen](../../media/2026/nkoarisambu/2026-09-13-workstation-launcher.jpg)

*A lab workstation showing the UjimaOS home screen on 2026-09-13.*

![A row of workstations under the windows of the computer lab](../../media/2026/nkoarisambu/2026-09-13-lab-window-wall.jpg)

*The window wall of the lab. The second workstation from the left shows the Circle app.*

Further media:

- [`2026-09-13-lab-corner.jpg`](../../media/2026/nkoarisambu/2026-09-13-lab-corner.jpg) — the other side of the lab.
- [`2026-09-circle-lock.mp4`](../../media/2026/nkoarisambu/2026-09-circle-lock.mp4) — the Circle app on one workstation and locked screens on others, after the installation of v0.5.0. 38 seconds, no sound.
- [`2026-09-lab-walkthrough.mp4`](../../media/2026/nkoarisambu/2026-09-lab-walkthrough.mp4) — a walk past the workstations, after the installation of v0.5.0. 19 seconds, no sound.
