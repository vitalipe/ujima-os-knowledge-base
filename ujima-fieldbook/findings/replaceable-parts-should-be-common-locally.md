---
type: finding
status: provisional
confidence: medium
last_updated: 2026-09-30
---

# Replaceable Parts Should Be Common Locally

## Finding

A part that wears out should be one that local shops already stock for other reasons. Parts that are specific to small computers could not be obtained reliably in Arusha. Parts shared with televisions and phones could.

## Evidence

Display cables:

- For the 2024 Nkoarisambu installation, a local shop custom-ordered micro-HDMI cables for the team.
- On 2026-07-26, four of those cables worked only intermittently, after about two years of use.
- In 2026 the team could not reach the shop's owner to order replacements.
- The team replaced the cables with HDMI-to-micro-HDMI adapters from its own stock and standard HDMI cables. All four connections worked reliably during testing.
- Vitali brought 15 adapters and Dani brought 10 more. Spares were left.

Other parts, observed while buying equipment in Arusha in 2026:

- Raspberry Pi 5 V power supplies and micro-HDMI adapters were the two hardest items to obtain.
- The team stopped using locally bought power supplies after a test board failed on one. The power supplies for Kimundo are official ones that Dani carried from Israel.
- 512 GB SD cards were not found for less than about USD 250. The largest card readily available was 256 GB.
- USB-to-Ethernet adapters were found only with a USB-C plug.
- Gadgetronix does not sell the 4 GB Raspberry Pi 5, and its lead time for other models is 3 to 5 days.

Consequences already seen:

- Nkoarisambu staff took the SD card out of the content server to replace a failed client card. Whether the server had already stopped working by then is not known.
- The Kimundo lab opened without a local content library, because the storage cards meant for it could not be replaced locally at an acceptable price.
- In 2024 the team spent several hours in Arusha searching for cable-management supplies.

## Alternative explanations

- The 2024 cables may simply have been of poor quality. That would say little about micro-HDMI cables in general.
- The adapters have been in service only since July 2026. They may fail as well.
- The team searched in Arusha. Supply in other cities, or through online orders, may differ.

## What this does not establish

- It does not establish that adapters last longer than cables.
- It does not establish prices or availability outside Arusha, or after 2026.
- It does not establish that any one supplier is unreliable. The shop that ordered the 2024 cables could not be reached; nothing more is known.

## Product or operational implication

- Prefer designs in which the parts that wear out have a common local equivalent. Standard HDMI cables are common locally because televisions use them.
- Where no local equivalent exists, bring spares and leave them on site.
- Record which spares were left at each site. For 2026 the record is partial: Nkoarisambu has two spare keyboard-and-mouse sets, and display adapters were left as spares.
- Hardware choices carry a supply cost. Every Raspberry Pi 5 and Raspberry Pi 500 needs a micro-HDMI connection and a specific power supply.

## Next validation step

At the next visit, count the adapters and cables that have failed at Nkoarisambu and Kimundo, and record which spares are still on site.

## Evidence links

- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
- [`../field-notes/2026/2026-09-04-kimundo-installation.md`](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../region/2026-general-notes.md`](../region/2026-general-notes.md)
- [`../sites/peace-matunda/2024-review.md`](../sites/peace-matunda/2024-review.md)
