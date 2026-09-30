---
date: 2026-07-26
site: nkoarisambu
type: field-visit
status: provisional
participants:
  - Vitali
  - Godson
  - Stewart
  - Alex
last_updated: 2026-09-29
---

# Nkoarisambu Raspberry Pi Lab Inspection and Repair

## Context

Vitali, Godson, and Stewart visited the team's pre-UjimaOS Raspberry Pi/Ubuntu room on Sunday, 2026-07-26. Alex joined later. No students or teachers were present; the timing was chosen deliberately so the team could inspect and repair the room without interrupting school activity.

The visit lasted approximately four to five hours.

## Purpose

The team aimed to:

- establish the actual condition of the Raspberry Pi clients, displays, peripherals, network equipment, and former content server;
- leave the existing plain Ubuntu system in a known usable condition before demonstrating UjimaOS;
- gather enough information to decide later whether and how UjimaOS should be installed.

This visit was maintenance of the pre-UjimaOS installation. UjimaOS was not installed.

## Initial direct observations

### Raspberry Pi clients and displays

- The room still contained 10 Raspberry Pi client stations.
- Nine Raspberry Pis were operational.
- The tenth Pi was the workstation previously seen without an HDMI connection or SD card. A deeper check established that it did not boot even with a known-good HDMI connection, power supply, and inserted SD card.
- The tenth Pi showed blinking activity during the boot attempt but did not reach a usable state.
- Vitali took the tenth Pi for later diagnosis.
- All 10 monitors worked.

The earlier assumption that the tenth station only lacked an HDMI cable and SD card was incorrect. The 2026-07-20 and 2026-07-22 basic checks had not established full operation of that client.

### Peripheral state

At the start of the visit:

- two mice were unavailable;
- three wireless keyboard-and-mouse USB receivers were unavailable;
- all wireless keyboards were present;
- four micro-HDMI cables worked intermittently and disconnected frequently;
- three USB headsets were present, but they were not tested;
- several workstations displayed low-battery warnings for wireless input devices.

The keyboard-and-mouse sets use one small USB receiver for both devices. Without the matching receiver, the corresponding keyboard and mouse cannot be used.

### Accounts

One Raspberry Pi used a separate password-protected teacher account. Alex asked the team to reflash it because he did not want shared computers to become restricted to individual users. He stated that no computer in the room should have limited access.

### Network and server equipment

- The room's Wi-Fi router was located and tested successfully.
- The original Raspberry Pi content server was located without an SD card and remained non-operational.
- The original 1 TB USB content drive produced I/O errors. Attempts to recover it were unsuccessful.
- The team had no SD card larger than 32 GB available for rebuilding the content server during this visit.

School staff had previously used the server's SD card to replace another failed client SD card.

### Bluetooth tethering evidence

Saved Bluetooth tethering entries were visible on some clients. Vitali interpreted the saved configuration as evidence that Bluetooth tethering had been used previously, but no one was asked to confirm this and tethered internet access was not tested.

## Repairs performed

### Client backup and reflash

The team used one working client as the source for a common plain Ubuntu client image.

For all nine working clients:

1. existing persistent files were backed up to Vitali's laptop using the existing backup script;
2. the client SD card was flashed from the common image;
3. the persistent partition mounted at `Downloads` and `Documents` was resized to approximately 20 GB;
4. the backed-up files were restored.

One client SD card produced I/O errors during image flashing and was replaced. The client that previously lacked an SD card received a card, but the Pi still did not boot and was taken for diagnosis.

The password-protected teacher workstation was included in the common reflash at Alex's request. Its files were backed up and restored with the same process.

### Display connections

The four unreliable micro-HDMI cables were replaced with micro-HDMI-to-HDMI adapters and standard HDMI cables. All four replacement connections worked reliably during testing.

## State at departure

- Nine Raspberry Pi clients booted and were confirmed operational with the plain Ubuntu image.
- All nine had an approximately 20 GB persistent partition, and their backed-up files had been restored.
- Only six clients were immediately usable because three keyboard-and-mouse receivers were absent.
- Two mice were also absent.
- The tenth Pi remained non-operational and left the site with Vitali for diagnosis.
- All monitors worked.
- The four replacement display connections worked reliably.
- The Wi-Fi router worked.
- The content server remained offline because its SD card was missing and its 1 TB USB drive had failed with I/O errors.

## Reported follow-up on 2026-07-27

Alex sent Vitali a message reporting that the three missing USB receivers and two missing mice had been found. According to Alex, teachers had used them with their laptops and forgotten to return them.

This recovery was reported by Alex and was not independently checked by the team.

## Vitali's interpretations

The following are Vitali's current interpretations, not direct field facts:

- The locally sourced micro-HDMI cables were poor quality. The local shop could not obtain reliable replacement micro-HDMI cables, while standard HDMI cables and adapters were available and worked reliably.
- Wireless keyboard-and-mouse combinations reduce cable wear, but dependence on one small removable receiver creates a different operational risk.
- Physical access to Raspberry Pis and removable receivers makes temporary borrowing easy even in a secure room. Vitali experienced the same failure mode personally after leaving his own mouse receiver in a computer in Israel.
- The ordinary desktop low-battery popup was easy to overlook. UjimaOS should surface peripheral battery problems more clearly.
- Saved Bluetooth tethering configuration is relevant to deciding whether UjimaOS should support Bluetooth tethering and what priority that support should receive. The saved entries do not establish how often tethering was used or whether it worked reliably.
- Using a separate external hard drive for local content added a failure point. Vitali now considers a larger server SD card a simpler design for this room.

## Agreed intentions

- Once the team obtains a larger SD card, it intends to restore local file sharing and local content on the content Raspberry Pi using the working Wi-Fi router.
- Vitali intends to diagnose and either repair or replace the tenth Raspberry Pi.
- Alex is interested in seeing UjimaOS. The team intends to demonstrate it in approximately one or two weeks.
- Whether and how UjimaOS should be installed will be decided after the demonstration. No UjimaOS installation decision was made during this visit.

## Unknowns

- Failure mode of the tenth Raspberry Pi
- Whether Bluetooth tethering previously provided working internet access

## Later clarification, recorded 2026-09-29

Vitali clarified the history of the display cables. The text above is unchanged.

- The micro-HDMI cables replaced during this visit were custom-ordered by a local shop for the 2024 installation. They failed after about two years.
- The adapters used as replacements came from the team's own stock, brought from abroad. They were not bought locally. The interpretation above could be read as saying that adapters were available in local shops; that was not the case.
- Standard HDMI cables are common locally.
- In 2026 the shop had grown, and the team could not reach its owner to order replacement cables.

The lesson Vitali draws is that an adapter with a standard HDMI cable is a better choice than a dedicated micro-HDMI cable. See [Replaceable Parts Should Be Common Locally](../../findings/replaceable-parts-should-be-common-locally.md).

Later events at this site:

- [UjimaOS demonstration, September 2026](2026-09-06-nkoarisambu-ujimaos-demo.md)
- [UjimaOS installation, 2026-09-13](2026-09-13-nkoarisambu-ujimaos-installation.md)

## Related media

The images contain no people and have been approved for publication.

![Low-battery warning on a Nkoarisambu workstation](../../media/2026/nkoarisambu/low.jpeg)

*The standard desktop displayed a small low-battery notification for a wireless keyboard.*

![Bluetooth tethering entries in the desktop's quick settings, with one device name covered](../../media/2026/nkoarisambu/tethering.jpeg)

*Saved Bluetooth tethering entries on one client. A personal device name has been covered in two places.*
