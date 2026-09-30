---
type: finding
status: provisional
confidence: high
last_updated: 2026-09-30
---

# The Physical Layer Is Part of the Product

## Finding

Computer-room durability depends on dust, cabling, peripheral choice, power equipment, local supply availability, and installation skill. These are not secondary details outside the product boundary.

## Evidence

- Peace Matunda accumulated damaging levels of dust by the 2024 review.
- Wired keyboards and exposed cables degraded significantly with younger users.
- Suitable cable-management equipment was difficult to obtain locally.
- Wireless peripherals were reported as a major improvement at Nkoarisambu.
- On 2026-07-24, several Nkoarisambu LTSP laptop keyboards had visibly missing or damaged keys, and at least two Ethernet cable plugs did not latch securely.
- On 2026-07-26, four unreliable micro-HDMI cables were replaced with adapters and standard HDMI cables, three keyboard-and-mouse receivers and two mice were absent, and several clients showed peripheral low-battery warnings.
- Alex reported the next day that teachers had borrowed the missing receivers and mice for laptops and forgotten to return them.
- A large UPS was considered necessary during the Peace Matunda installation because of severe power instability.
- By 2024, local grid reliability had improved enough that the Nkoarisambu room was deployed without a room-level UPS.

Evidence added from the rest of the 2026 field work:

- On 2026-07-27, all 10 Peace Matunda workstations were working. At the start of the 2024 review only two were. The NUCs mounted on the back of the monitors still held, but some monitor stands were shaky.
- Staff reported that most Peace Matunda keyboards had been changed back to wired ones during 2025. Most of the wireless keyboards installed in 2024 were therefore replaced. The reason is unknown.
- One Peace Matunda monitor no longer works. Staff reported an accident involving a child.
- There was dust in the Peace Matunda room in 2026. It was much better than in 2024, but the room is not really maintained.
- The micro-HDMI cables that failed at Nkoarisambu had been custom-ordered in 2024 and lasted about two years. Their replacements had to be brought from abroad.
- The Kimundo room fits eight workstations. The team had wanted 10.
- Adding electrical outlets to the Kimundo room delayed the installation. The community added them during August.
- An extension cord rated for 16 A nearly caught fire when used with an electric kettle. The team now brings power supplies from abroad.
- The area had 13 days of announced daytime outages and 5 to 6 days of shorter unannounced outages during 66 days in 2026. Kimundo was given a room-level UPS.
- Two Raspberry Pi 5 boards stopped booting in 2026, one of them during a blackout.

Two parts of this finding now have their own pages: [Replaceable Parts Should Be Common Locally](replaceable-parts-should-be-common-locally.md) and [Power Quality Varies Within One Village](power-quality-varies-within-one-village.md).

## What this does not establish

It does not establish one universal hardware configuration for every site, that all used laptops and wired networks will develop the same faults, or that absent removable peripherals were permanently lost.

The return to wired keyboards at Peace Matunda does not establish that wireless peripherals failed there. The reason for the change is not known. It does qualify the earlier evidence, which came from Nkoarisambu staff, that wireless peripherals are a major improvement.

The 2026 outages were mostly announced works on one transmission project. They do not establish that the grid is less reliable than it was in 2024.

## Product implication

Site assessment and physical deployment guidance should be treated as core UjimaOS work, not optional installation advice.

## Evidence links

- [`../sites/peace-matunda/2024-review.md`](../sites/peace-matunda/2024-review.md)
- [`../sites/nkoarisambu/2026-current-condition.md`](../sites/nkoarisambu/2026-current-condition.md)
- [`../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md`](../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md)
- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
- [`../field-notes/2026/2026-07-27-peace-matunda-inspection.md`](../field-notes/2026/2026-07-27-peace-matunda-inspection.md)
- [`../field-notes/2026/2026-09-04-kimundo-installation.md`](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../region/2026-general-notes.md`](../region/2026-general-notes.md)
