---
type: finding
status: provisional
confidence: high
last_updated: 2026-07-27
---

# Automatic Reset Protects Stability but Can Destroy Work

## Finding

Restoring the ordinary home-directory state at boot can reduce workstation degradation, but persistence must be visible, documented, and large enough for real use. A technically persistent path is not sufficient when users must discover its boundary through experience or compete for limited capacity.

## Evidence

- Peace Matunda's manual Clonezilla recovery was too complex for nontechnical staff.
- A boot-time clean-home restoration was introduced in 2024.
- A deeper inspection on 2026-07-26 confirmed nine operational Nkoarisambu Raspberry Pi clients; the earlier impression that all 10 operated was incorrect.
- Nkoarisambu's `Downloads` and `Documents` directories are mounted from a separate persistent partition and survive reboot.
- Teachers learned informally that ordinary reset-area files disappear while `Downloads` and `Documents` persist; the intentional design was not clearly explained or documented.
- Some of that operational knowledge was lost as teachers changed.
- The persistent partition appeared to be approximately 6 GB, and staff reported deleting one subject's material to make room for another.
- Vitali identified the small partition size as a configuration mistake in the team's 2024 installation.
- The server-dependent `share` mount was inactive, removing the former shared-content path.
- On 2026-07-26, the team backed up all persistent files from the nine working clients, reflashed them, resized each persistent partition to approximately 20 GB, and restored the files.

## What this does not establish

- The surviving clients do not prove that the reset mechanism alone caused stability. The sites differ in hardware, users, and operating conditions.
- The reset does not delete all user files. `Downloads` and `Documents` are persistent mounts.

## Product implication

A resettable session needs visibly distinct disposable and persistent locations, enough persistent capacity for teaching material, clear staff documentation, and behavior that remains understandable when persistent or network mounts are unavailable.

## Evidence links

- [`../sites/peace-matunda/2024-review.md`](../sites/peace-matunda/2024-review.md)
- [`../field-notes/2026/2026-07-20-nkoarisambu-first-return.md`](../field-notes/2026/2026-07-20-nkoarisambu-first-return.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
