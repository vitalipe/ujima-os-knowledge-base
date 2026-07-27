---
date: 2026-07-24
site: nkoarisambu
type: field-visit
status: provisional
participants:
  - Vitali
  - one teacher
last_updated: 2026-07-27
---

# Nkoarisambu LTSP Room Inspection

## Context

Vitali visited the Reneal LTSP room alone after school. One teacher opened the room and showed him around. No students were present.

The visit lasted approximately 30 minutes. Its purpose was to inspect the room without interrupting a class and make a limited assessment of the two laptops previously reported as broken.

This was not a complete one-by-one hardware, software, or account inspection.

## Direct observations

### Workstation count and startup state

- The room contained exactly 20 laptop workstations.
- Eighteen laptops powered on and reached the login screen.
- Reaching the login screen was the limit of the general workstation check. Applications, keyboards, storage, and other functions were not tested on every laptop.
- Two laptops did not reach a usable login state.

### Two unusable laptops

One laptop did not establish an Ethernet link:

- Vitali tested it with several cables known to work on other workstations.
- No Ethernet link lights appeared.
- Cable plugs did not fit securely in the laptop's Ethernet port.
- The exact electrical or mechanical failure was not diagnosed.

The second laptop did not power on. Vitali did not have tools to diagnose it.

### Physical wear

- Several laptop keyboards had visibly missing or damaged keys. The number of affected keyboards was not counted.
- At least two Ethernet cable plugs did not click securely into place and could disconnect when moved.
- The exact condition of every plug and port was not inspected.

### Account use

The teacher logged into a client using a numbered account corresponding to the workstation number. The observed operational pattern was a workstation-number account, such as workstation 1 using student1.

### Offline content

The room exposed an offline web portal as a prominent content interface.

### Local internet equipment

- A portable Airtel cellular Wi-Fi router was present on the teacher's desk.
- A second portable Airtel router was connected to the LTSP server through Ethernet.
- Vitali did not test internet access through either router.

### Server startup

- The server displayed an unspecified error or warning indicator. Vitali could not inspect it without administrative access.
- The boot menu contained entries labelled `main system` and `main system (disk2)`, along with several recovery options.
- The physical disk layout was not inspected.
- On the first restart attempt, the server reached a blank black screen instead of completing startup.
- After another restart, the server booted successfully.

Vitali stopped at this level of observation because he did not have administrative credentials or explicit permission to investigate the unfamiliar server more deeply.

## Reported by the teacher

The teacher reported that:

- the portable Airtel router on the teacher's desk was his personal device;
- the Airtel router connected to the LTSP server did not currently provide internet;
- the server's need for another restart after the blank screen was "normal";
- students do not have personal accounts and use numbered workstation accounts instead.

The router state, internet topology, account database, and reason for the server startup behavior were not independently verified.

The account statement conflicts with the unclear account description recorded on 2026-07-22. Vitali believes he most likely misunderstood the earlier explanation. In either case, the observed numbered-account workflow indicates that personal accounts are not widely used.

## Tests performed

- Counted all 20 laptop workstations.
- Confirmed that 18 powered on and displayed a login screen.
- Tested the affected Ethernet connection with several known-good cables.
- Observed one successful login with a numbered workstation account.
- Observed the server fail to complete one restart and then boot after another restart.

No server login, configuration inspection, disk inspection, network diagnosis, application inventory, or complete workstation test was performed.

## Vitali's interpretations

The following are Vitali's current opinions, not direct field facts:

- Modern Wi-Fi, particularly 802.11ac or newer, is preferable to classroom Ethernet because it avoids cable and connector failures.
- Used laptops are attractive because of price and availability, but their integrated keyboards, ports, batteries, and varied hardware create poor user experience and high operational cost in a shared classroom.
- If laptops are used, Vitali considers external monitors, keyboards, and mice the only reasonable durable arrangement.
- Vitali believes the classroom functions observed in the LTSP system could be delivered through a modern peer-to-peer design without a central LTSP dependency.
- Vitali found no evidence during these visits that students use office software. This is an absence of observed use, not evidence that office software is never used.
- Vitali found no observed workflow that requires heavy desktop software or a conventional desktop environment. The educational workflows observed so far could be delivered through a browser.
- Internet and local networking must require effectively zero local configuration or they are unlikely to remain in use.
- The teacher's statement and the observed numbered workstation-account pattern indicate that personal student accounts are not part of normal room operation.
- Vitali believes the physical arrangement of a small laptop screen, embedded keyboard, and attached Ethernet cable makes it easy to pull or move the cable during normal use, creating repeated strain on plugs and ports. Loose cable retention was directly observed on some workstations, while the broader causal explanation remains Vitali's interpretation.
- The offline portal looked familiar and appeared similar to the portal the team copied with permission in 2024, but this was not technically verified.

## Decisions and possible next steps

- After the visit, Vitali ordered a USB Ethernet adapter as a possible workaround for the affected laptop. It has not arrived, and compatibility with pre-boot PXE operation has not been established.
- No deeper server intervention is planned while the system remains usable and the school has not requested it.

## Unknowns

- Exact fault in the affected Ethernet port
- Failure mode of the laptop that does not power on
- Meaning of the server warning or error indicator
- Cause of the first restart ending at a blank screen
- Physical disk layout and purpose of the second boot entry
- Internet topology and reason the server-connected Airtel router does not provide internet
- Whether and how students use office software

## Related media

The school gave permission for UjimaOS to publish the following equipment photographs. No people are visible.

![LTSP laptop keyboard with multiple missing keys](../../media/2026/nkoarisambu/LTSP/laptop_keyboard1.jpeg)

*Representative LTSP laptop keyboard with visibly missing keys. This image does not establish how many keyboards are affected.*

![Ethernet cable connected to the affected LTSP laptop](../../media/2026/nkoarisambu/LTSP/laptop_bad_eth.jpeg)

*Ethernet connection during testing of the affected laptop. The port assessment comes from tests with several known-good cables, not from the photograph alone.*
