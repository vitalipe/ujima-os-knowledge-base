---
type: product-idea
status: unvalidated
last_updated: 2026-09-29
---

# Second-Hand x86 Laptops as Workstations

Source: Vitali's interpretation after the 2026 field work. It has not been tested.

## The idea

Use second-hand x86 laptops as workstations instead of new Raspberry Pi hardware.

Vitali's opinion is that an old x86 laptop with 4 GB of memory would serve users better than a Raspberry Pi 5 with 2 GB.

## The problem it may solve

- Raspberry Pi hardware is hard to buy locally and expensive when it can be bought. See the [2026 region notes](../../ujima-fieldbook/region/2026-general-notes.md).
- Memory is a cost constraint. The team set out to test 2 GB as a minimum and has not yet done so.

## Evidence supporting the problem

- Gadgetronix quoted 850,000 TZS plus VAT for an 8 GB Raspberry Pi 5 and does not sell the 4 GB model.
- Power supplies and micro-HDMI adapters for the Raspberry Pi had to be brought from abroad.
- Observed use is mostly the web browser. This rests on about four to six early users at Kimundo and on staff reports from Nkoarisambu.

## Reasoning

This is Vitali's reasoning, not a measured result:

1. Most use is in the browser.
2. Web applications need a lot of memory.
3. Memory is therefore the limit that users will hit first, before processor speed.

## Evidence against, or not yet weighed

- The LTSP room at Nkoarisambu runs on 20 older laptops. On 2026-07-24 several had missing or damaged keys, one did not power on, and one could not establish a network link. See the [LTSP room inspection](../../ujima-fieldbook/field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md).
- Nkoarisambu staff value the 24-inch monitors because two or three students can share one workstation. A laptop screen is much smaller.

## Assumptions

The assumptions and the test below were drafted while filing this idea. The team has not reviewed them.

- Second-hand laptops can be bought locally at an acceptable price. No prices have been recorded.
- Their keyboards, batteries, and hinges survive a shared room.
- UjimaOS runs on x86. It does not today, and the port is deferred. See [Platform Support](../../ujima-technical/architecture/platform-support.md).

## Cheapest field test

1. Record prices and condition of second-hand laptops on sale in Arusha.
2. Run the same web applications on a Raspberry Pi 5 with 2 GB and on a laptop with 4 GB, and compare how they respond. This needs no x86 port.
