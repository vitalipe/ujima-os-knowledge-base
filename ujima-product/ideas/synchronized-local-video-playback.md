---
type: product-idea
status: unvalidated
last_updated: 2026-09-29
---

# Synchronized Local Video Playback

Source: requested by Nkoarisambu teachers at the demonstration of UjimaOS v0.4.0 in September 2026.

## The idea

Show the same video file on every monitor in the room at the same time. Each machine plays the file locally. Only one computer plays the sound.

## The problem it may solve

A teacher wants to show one video to the whole class. The school has no large display at the front of the room.

## Evidence supporting the problem

- On 2026-07-22, video mirrored to every screen in the LTSP room showed visible lag and tearing. See the [classroom observation](../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md).
- On the same day the teachers said they would prefer one large display at the front of the class for video.
- In September 2026 the teachers asked for synchronized playback. See the [demonstration note](../../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md).

According to Vitali, the teachers still prefer a large display. A large display is expensive, and synchronized playback is a substitute for it.

## Why local playback

Vitali identifies local playback as the key point. The likely reason is that mirroring sends a moving picture over the network to every screen, while local playback needs only a signal to start, because each machine already has the file. This explanation was drafted while filing the idea. Nothing has been built or measured.

## Assumptions

The assumptions and the test below were drafted while filing this idea. The team has not reviewed them.

- The video file is already on every machine. That depends on file sharing, which is planned for v0.6.0, or on copying by USB drive.
- Playback that starts at nearly the same moment on every machine is close enough for a class.
- One source of sound is loud enough for the room. Staff said in July that speakers would be useful.

## Cheapest field test

Copy one video to every machine in the Nkoarisambu lab by USB drive. Start it on all machines at the same moment, by hand if necessary, and ask the teachers whether the result is good enough to teach with.

## Related requirement

Requirement R10 in the [field-derived requirements](../field-derived-requirements.md).
