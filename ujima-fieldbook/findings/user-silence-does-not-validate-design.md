---
type: finding
status: provisional
confidence: high
last_updated: 2026-07-22
---

# User Silence Does Not Validate a Design

## Finding

Users may tolerate severe workflow problems, adapt around them, or understand them as local mistakes rather than report a system-design problem.

## Evidence

- Nkoarisambu teachers learned through experience that files in the ordinary reset area disappear after reboot.
- They understood that `Downloads` and `Documents` persisted, but the underlying design was not clearly explained or documented.
- Informal knowledge about the storage boundary was partially lost as teachers changed.
- Limited persistent capacity forced teachers to remove existing teaching material to add new files.
- Teachers manually copy files to every Raspberry Pi workstation by USB.
- Staff still describe the computer room as valuable and prioritize stability.

## What this does not establish

The evidence does not show that teachers caused the storage problem or that a lack of complaints means the workflow is acceptable.

## Product implication

Evaluation must include direct observation and specific workflow questions. Persistence boundaries, capacity limits, and operational behavior should be visible without relying on informal staff handover.

## Evidence links

- [`../field-notes/2026/2026-07-20-nkoarisambu-first-return.md`](../field-notes/2026/2026-07-20-nkoarisambu-first-return.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
