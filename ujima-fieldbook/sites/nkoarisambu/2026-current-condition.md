---
type: site-status
site: nkoarisambu
date: 2026-07-26
status: provisional
last_updated: 2026-09-29
---

# Nkoarisambu Current Condition - July 2026

This snapshot combines evidence from visits between 2026-07-20 and 2026-07-26. The 2026-07-26 visit included backup, reflash, storage resizing, and direct boot testing of the Raspberry Pi clients.

**Later change:** this page describes the lab while it ran Ubuntu. On 2026-09-13 the lab's machines were re-flashed with UjimaOS v0.5.0. The storage and reset model described below no longer applies to the running system. See the [2026 UjimaOS installation](2026-ujimaos-installation.md). The page is kept unchanged below as the July record.

## Hardware

- Nine Raspberry Pi clients were confirmed operational after reflash and testing on 2026-07-26.
- A tenth Pi did not boot with a known-good display connection, power supply, and inserted SD card. It showed blinking activity and was taken by Vitali for diagnosis.
- The earlier basic inspections had not established full operation of the tenth client.
- All 10 24-inch monitors worked.
- Four unreliable micro-HDMI cables were replaced with micro-HDMI-to-HDMI adapters and standard HDMI cables; the replacement connections worked reliably during testing.
- Wireless keyboard-and-mouse combinations remain in use and depend on one USB receiver per set.
- At departure on 2026-07-26, three receivers and two mice were missing, leaving six clients immediately usable.
- On 2026-07-27, Alex reported that all three receivers and both mice had been found after teachers had used them with laptops and forgotten to return them. The team did not independently retest them.
- Three USB headsets were present but were not tested.
- Several clients displayed low-battery warnings for wireless input devices.
- School staff report that the monitors allow two or three students to share one workstation. This benefit was not directly observed during the 2026-07-22 classroom session.
- Staff describe wireless keyboards and mice as a significant improvement and want peripherals labelled by workstation.
- Headphones are acceptable to staff, and speakers are also wanted.

## Local infrastructure

- The original Raspberry Pi content and file server remains non-operational and was found without an SD card.
- Staff reported that its SD card had been used to replace a failed client card.
- The original 1 TB USB content drive produced I/O errors and could not be recovered.
- The room's Wi-Fi router was located and tested successfully.
- The inactive server previously provided local file sharing, Kiwix content, video storage, and internet gateway functions.
- Its `share` network mount is therefore unavailable on clients.
- The school purchased a Windows computer and attempted to fill part of the file-sharing gap. Its current role remains unknown.

## Storage and reset model

- The ordinary home-directory state is replaced with a clean copy after reboot.
- `Downloads` and `Documents` are mounted from a separate persistent partition and are not part of the reset area.
- On 2026-07-26, all nine working clients were reflashed with a common plain Ubuntu image.
- Existing persistent files were backed up before reflash and restored afterward.
- The persistent partition mounted at `Downloads` and `Documents` was resized to approximately 20 GB on all nine clients.
- One client SD card produced I/O errors during flashing and was replaced.
- Teachers use `Downloads` and `Documents` for persistent teaching materials.
- Teachers learned the distinction between reset and persistent locations informally rather than from clear documentation.
- As teachers changed, some of this operational knowledge was lost.
- Before the resize, staff reported that the former approximately 6 GB capacity had forced a teacher to delete another subject teacher's material before adding new files.

The evidence does not show teacher error or deletion of all user files on reboot.

## Software and document workflows

Office software, a browser, and a PDF reader were directly observed on 2026-07-22. Staff also report using video playback and describe PDFs, exams, office documents, and other learning materials as important. They described using PDF files containing exam questions while students answer on paper; whether they use other exam workflows remains unknown.

Teachers currently distribute material by downloading it to an Android phone, moving it to a USB drive, and copying it to each workstation individually. The inactive local server has removed the former network-based shared-content path.

Teachers have reported difficulty opening some documents in LibreOffice. The affected formats and failure modes remain unknown.

## Internet

- Internet was unavailable in both computer rooms during the 2026-07-22 visit.
- The LTSP client network used wired Ethernet, while the team's Raspberry Pi/Ubuntu installation used Wi-Fi.
- Staff report that both rooms previously had internet access.
- Staff report that the school has an unlimited cellular-data plan and poor reception.
- The relationship between cellular service, Wi-Fi, and wired Ethernet, as well as the failure cause, has not been verified.

No specific internet device has been established as broken, and the available evidence does not establish that internet at the site is inherently unusable.

## Usage

Staff describe the Raspberry Pi room as heavily used for open-access or library-like activity, teacher preparation, and document sharing. During the 2026-07-22 visit, three teachers were present, at least one appeared to be preparing lesson material, and several students were briefly present before leaving.

The visit did not directly observe a structured lesson in the Raspberry Pi room. Staff would like more structured lessons, but the desired workflow and current blockers remain unclear. Current open-access use does not by itself establish the school's preferred operating model.

Physical evidence supporting substantial use includes replacement of wireless-keyboard batteries and damaged peripherals, along with the school's attempt to recreate local file sharing.

One client had been changed to a separate password-protected teacher account. Alex requested that it be returned to the common setup because no shared computer should be limited to one person. The team backed up its files, reflashed it, and restored the files.

## Stated priorities and needs

- Staff value stability more than comfort or additional features.
- Manual document distribution needs a room-wide alternative.
- Persistent and disposable storage locations need to be visibly distinguishable and documented.
- Peripheral battery warnings need to be visible enough to prompt action.
- Small removable receivers need an ownership and return workflow.
- Alex stated that shared computers should not become restricted to individual users.

## Evidence

- [`../../field-notes/2026/2026-07-20-nkoarisambu-first-return.md`](../../field-notes/2026/2026-07-20-nkoarisambu-first-return.md)
- [`../../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
