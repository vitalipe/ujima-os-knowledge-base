---
type: product-questions
status: active
last_updated: 2026-09-30
---

# Open Product Questions

Questions marked **new** were added after the August and September 2026 field work. A note under a question records evidence that bears on it without settling it.

## Persistence

- What should persist locally by default?
- Should personal persistence use removable USB storage?
- How should the interface explain disposable and persistent locations?
- **New:** does the Files app introduced in v0.5.0 remove the confusion that older users showed after downloading a file?

Note: v0.5.0 added support for users' USB drives. Whether people use a drive to carry their own work has not been observed.

## Classroom orchestration

- Do teachers mainly need coordinated application launching, file distribution, screen viewing, or full remote control?
- Should classroom management be an optional application rather than part of the base shell?
- How does actual LTSP use compare with the independent-client room?
- **New:** will Nkoarisambu teachers use the Circle app and focus mode in real lessons?
- **New:** is synchronized video playback on every monitor good enough to replace a large display at the front of the class?

Note: at the September 2026 demonstration, Nkoarisambu staff liked remote administration and focus mode, and asked for synchronized video and file sharing. File distribution remains the biggest unmet need. In UjimaOS the administration tools appear only while an admin USB stick is inserted.

## Local services

- Should content and file services run on a separate appliance or be replicated among clients?
- How can a nontechnical operator see that a server is healthy?
- What is the simplest replacement and restore procedure?
- **New:** where should local content be stored? The options raised so far are a dedicated Raspberry Pi, the OpenWrt router with an internal drive, and existing UjimaOS machines with larger SD cards that share content between them.
- **New:** what should run the content service? The options raised so far are Internet-in-a-Box (IIAB), UjimaOS itself, and a plain Linux server.

Note: both content servers the team installed before UjimaOS are out of service. Local content is planned for Kimundo and Nkoarisambu after the next UjimaOS version. No option has been chosen.

## Connectivity

- Can local caching and text-first access make intermittent mobile data useful?
- How should the system represent the difference between connected, slow, and effectively unusable internet?
- Should UjimaOS support Bluetooth tethering, and what priority should it have relative to Wi-Fi and a shared cellular router?
- **New:** who pays for a room's internet once the team stops, and what happens to the room if nobody does?
- **New:** what content policy should apply to internet access in a school lab, and how does UjimaOS enforce it?

Note: Kimundo has a working 4G connection of 10 to 20 Mbps, paid by the team for six months in advance. The Nkoarisambu lab will be connected once a content policy exists.

## Applications

- Which document formats are failing in LibreOffice?
- Is the core application set primarily browser, office, video, and local content?
- Which additional applications are actually used rather than merely installed?
- **New:** is a full-screen browser with a file manager enough for an open public room?
- **New:** do the users of a public room want access to an AI assistant, and how would personal state be kept on a shared machine?

Note: about four to six early users at Kimundo all used the web browser. The sample is small and was invited by the team.

## Hardware baseline

- Can the full UjimaOS shell, browser, office, video, and classroom workflows remain responsive with 2 GB RAM?
- Which applications should be excluded or constrained on a 2 GB system?
- Does local AI require a separate higher-memory machine rather than raising every client's baseline?
- **New:** would second-hand x86 laptops with 4 GB serve users better than new Raspberry Pi hardware with 2 GB?
- **New:** when should UjimaOS be ported to x86?

Note: the 2 GB test has not been done. The Kimundo machines have 8 GB and the Nkoarisambu machines have 4 GB, so neither room tests the 2 GB baseline. The x86 port is deferred until the feature set has stabilized. See [Platform Support](../ujima-technical/architecture/platform-support.md).

## Physical deployment

- What station-label system works for wireless keyboards, mice, headphones, power, and display adapters?
- What dust-management procedure can local staff realistically follow?
- **New:** does a room need a UPS, and how large should it be?
- **New:** which spare parts should be left at each site, and how are they tracked?

Note: Kimundo has a UPS and Nkoarisambu does not. The Kimundo UPS ran the room for about 15 minutes in a test. The team intends to compare the two rooms but has no measurement plan. See [Power Quality Varies Within One Village](../ujima-fieldbook/findings/power-quality-varies-within-one-village.md).

## Operation by local people

- **New:** what does a non-technical volunteer need in order to keep a UjimaOS room running?
- **New:** how does someone looking after a room contact the team?
- **New:** how does the team learn that something in a room has failed or been changed, without visiting?

Note: see requirement R11 in the [field-derived requirements](field-derived-requirements.md).
