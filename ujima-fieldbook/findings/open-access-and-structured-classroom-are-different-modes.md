---
type: finding
status: provisional
confidence: medium
last_updated: 2026-09-29
---

# Open Access and Structured Classroom Use Are Different Modes

## Finding

Independent, library-like use and coordinated teacher-led use are distinct operating modes with different workflows. A school may need both, and current usage alone does not establish which mode it prefers.

## Evidence

- Nkoarisambu staff described heavy open-access and teacher-preparation use of the Raspberry Pi room.
- Teachers distribute files to Raspberry Pi workstations one at a time with USB storage.
- A structured mathematics class was directly observed in the Reneal LTSP room, with more than 30 students using PDFs and physical notebooks.
- The LTSP teacher interface mirrored a PDF, mirrored video, and opened an application across client machines.
- Mirrored video showed lag and screen tearing, while ordinary PDF use did not show the same observed performance problem.
- A structured lesson was not directly observed in the Raspberry Pi room.
- Staff said they want more structured use of that room, but the desired workflow and current blockers remain unclear.
- On 2026-07-26, one Raspberry Pi had been changed to a separate password-protected teacher account. Alex asked the team to return it to the common setup because shared computers should not be limited to one person.

Evidence added from the rest of the 2026 field work:

- The two UjimaOS deployments sit at opposite ends. Kimundo is an open public room with no teacher and no supervisor. Nkoarisambu is a school lab where teachers want coordinated lessons.
- At the demonstration of UjimaOS v0.4.0, Nkoarisambu staff liked the remote administration in the Circle app. Focus mode, which holds a machine on one application, drew the strongest reaction. This is Vitali's account of their reactions.
- The teachers then asked for synchronized video playback on every monitor and for file sharing between machines.
- At Kimundo, Vitali expects remote management to be used little. About four to six early users all used the web browser.
- In UjimaOS the administration tools appear only while an admin USB stick is inserted. Both rooms run the same system, and the structured mode is present only when someone brings the stick.

## Display distinction

Staff previously reported that 24-inch workstation monitors allow two or three students to share one Raspberry Pi workstation. This small-group benefit was not directly observed during the 2026-07-22 class session.

Teachers separately requested one large front-of-class display for whole-class material and video. A presentation display and workstation monitors support different needs and should not be treated as interchangeable.

According to Vitali, the teachers' later request for synchronized video on every monitor does not replace that preference. A large display is expensive, and synchronized playback is a substitute for it.

## What this does not establish

- Current open-access use does not prove that library-style use is the school's preferred model.
- The observation does not establish that one room or architecture is generally superior.
- Differences in hardware, display size, networking, teacher controls, training, and operating practice confound a direct comparison.
- Reactions at a demonstration do not establish that teachers will use the Circle app or focus mode in lessons. No lesson using UjimaOS has been observed.
- The Kimundo observations come from a small group invited by the team before the room opened.

## Product implication

UjimaOS should preserve independent use while supporting coordinated document distribution and optional structured-lesson workflows. Ordinary account changes should not permanently reserve a shared workstation for one person. Whole-class presentation should be treated separately from interactive work on student workstations.

## Evidence links

- [`../field-notes/2026/2026-07-20-nkoarisambu-first-return.md`](../field-notes/2026/2026-07-20-nkoarisambu-first-return.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
- [`../sites/nkoarisambu/classroom-observations.md`](../sites/nkoarisambu/classroom-observations.md)
- [`../field-notes/2026/2026-09-04-kimundo-installation.md`](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md`](../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md)
- [`../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md`](../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md)
