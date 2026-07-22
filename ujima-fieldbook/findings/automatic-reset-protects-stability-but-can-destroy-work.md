---
type: finding
status: provisional
confidence: high
last_updated: 2026-07-21
---

# Automatic Reset Protects Stability but Can Destroy Work

## Finding

Restoring a clean home directory at boot materially reduces workstation degradation, but an invisible reset boundary causes file loss and user confusion.

## Evidence

- Peace Matunda's manual Clonezilla recovery was too complex for nontechnical staff.
- A boot-time clean-home restoration was introduced in 2024.
- In 2026 all 10 Nkoarisambu Raspberry Pi clients remained operational.
- Nkoarisambu teachers reported lost files and assumed the loss was their own mistake.

## What this does not establish

The surviving clients do not prove that the reset script alone caused the hardware and software stability. The two sites differ in hardware, users, and operating conditions.

## Product implication

A resettable session must be paired with an explicit and reliable persistence model. Users should understand which files survive and where to save them.

## Evidence links

- [`../sites/peace-matunda/2024-review.md`](../sites/peace-matunda/2024-review.md)
- [`../field-notes/2026/2026-07-20-nkoarisambu-first-return.md`](../field-notes/2026/2026-07-20-nkoarisambu-first-return.md)
