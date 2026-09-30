---
type: finding
status: provisional
confidence: low
last_updated: 2026-09-30
---

# Power Quality Varies Within One Village

## Finding

Power conditions differ between sites that are less than 2 km apart, and locally sold power equipment cannot be relied on. The team cannot yet say what protection a room needs.

## Evidence

Observed in 2026:

- Lights flicker frequently in the part of the village around the Kimundo lab.
- The area had 13 days of announced daytime outages and 5 to 6 further days with unannounced outages of about 4 to 5 hours, during 66 days.
- Two Raspberry Pi 5 boards do not boot and show the same symptom. One is the tenth client from Nkoarisambu. The other is a board the team used for testing.
- The test board stopped working during a blackout, while running on a locally bought power supply.
- An extension cord rated for 16 A nearly caught fire when Vitali used it with an electric kettle.
- Peace Matunda's UPS from 2023 was unplugged and unused, and showed an error code the team could not identify. The room's 10 workstations were running without it.
- Nkoarisambu has run without a UPS since 2024. Nine of its 10 clients were working in July 2026.
- At Kimundo, the UPS kept the whole room running for about 15 minutes in a test.

Reported by Vitali:

- The part of the village around the Kimundo lab has more power trouble than the upper area, where Peace Matunda and Nkoarisambu are located.
- Nobody on the team has electrical expertise.

Decisions:

- The team uses official Raspberry Pi power supplies brought from abroad, not locally bought ones.
- Kimundo was given a room-level UPS, partly as a test. The team wants to learn whether a UPS is needed and how large it should be.

## Interpretation

These are Vitali's interpretations:

- The flicker near the Kimundo lab is caused by voltage drops.
- The two boards failed because of an SPI EEPROM error, possibly caused by the loss of power.
- Power equipment sold locally is of very low quality, with no guarantee that it will last.

## Alternative explanations

- The two boards may have failed for unrelated reasons. Only the test board is known to have been running on a locally bought power supply during a blackout.
- The flicker may come from the wiring of nearby buildings rather than from the supply.

## What this does not establish

- It does not establish that a UPS prevents board failures.
- It does not establish how large a UPS a room needs.
- The difference between the two parts of the village rests on observation. Nothing was measured in either place.
- The 2026 outage counts are dominated by one transmission project. They do not describe a normal year.

## Product or operational implication

- Clean recovery after an abrupt loss of power remains the baseline for every site. See requirement R9 in the [field-derived requirements](../../ujima-product/field-derived-requirements.md).
- Power supplies and power strips are part of the hardware list, and should be bought where their quality is known.
- Protection beyond that is a decision for each site, and the team currently makes it without evidence.
- The Kimundo UPS is not connected to the machines, so they cannot shut down in response to a power cut. It carries the room through interruptions of up to about 15 minutes.
- The team needs advice from someone with electrical expertise.

## Next validation step

- Record hardware failures at Kimundo, which has a UPS, and at Nkoarisambu, which has none, over the same months.
- Log outages, and voltage if possible, at Kimundo and at one site in the upper area.

## Evidence links

- [`../region/2026-general-notes.md`](../region/2026-general-notes.md)
- [`../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md`](../field-notes/2026/2026-07-26-nkoarisambu-raspberry-pi-lab-repair.md)
- [`../field-notes/2026/2026-07-27-peace-matunda-inspection.md`](../field-notes/2026/2026-07-27-peace-matunda-inspection.md)
- [`../field-notes/2026/2026-09-04-kimundo-installation.md`](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md`](../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md)
