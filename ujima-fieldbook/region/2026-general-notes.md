---
type: region-notes
region: tengeru
year: 2026
status: provisional
observation_period: 2026-07-15 to 2026-09-18
last_updated: 2026-09-30
---

# Tengeru Area: 2026 General Notes

Conditions that affected all three sites during the 2026 field work: electricity, mobile internet, and the local supply of hardware.

## Basis

Unless stated otherwise, these notes are Vitali's observations over 66 days in the area, from 2026-07-15 to 2026-09-18. Vitali checked the outage dates and counts against a chat log he kept at the time.

Internet speeds were measured. Outages were not logged with an instrument, and voltage was not measured.

## Electricity

### Announced grid works

Reported by the Tanzania Electric Supply Company (TANESCO), in a statement carried by Mwananchi on 2026-07-28:

- planned outages in two windows, 2026-07-30 to 2026-08-04 and 2026-08-11 to 2026-08-17;
- the outages allowed new lines to be pulled and connected on the 400 kV Chalinze–Dodoma transmission project;
- some areas in five zones were affected, including the Northern Zone;
- the project was expected to be complete by 2026-08-21.

The statement gives no daily hours and does not name Arusha or Tengeru.

Source: [Mwananchi, 2026-07-28](https://www.mwananchi.co.tz/mw/habari/kitaifa/mradi-wa-njia-ya-umeme-kilovolti-400-chalinze-dodoma-wafikia-asilimia-94-5539792) (in Swahili).

### Observed outages

Observed by Vitali in the Tengeru area:

- Power was off on every day of both announced windows, 13 days in total, from about 06:00 until 18:00 or 19:00.
- On a further 5 to 6 days there were unannounced outages of about 4 to 5 hours each. Their dates were not kept.

According to Vitali, the announcement describes the minimum. It gave no hours, and the unannounced outages came on top of it.

One outage outside the announced windows is documented separately: a regional outage on 2026-07-21 cancelled two planned classroom observations. See the [field note for 2026-07-20](../field-notes/2026/2026-07-20-nkoarisambu-first-return.md).

### Power quality near the Kimundo lab

- **Observed:** lights flicker frequently in the part of the village around the Kimundo lab.
- **Interpretation (Vitali):** the flicker is caused by voltage drops.
- **Reported by Vitali:** that part of the village has more power trouble than the upper area, where Peace Matunda and Nkoarisambu are located.

### Quality of local power equipment

- **Observed:** an extension cord rated for 16 A nearly caught fire when Vitali used it with an electric kettle.
- **Observed:** one of the team's test Raspberry Pi 5 boards stopped booting during a blackout, while running on a locally bought power supply.
- **Interpretation (Vitali):** power equipment sold locally is of very low quality, and there is no guarantee that it will last.
- **Decision:** the team uses official Raspberry Pi power supplies brought from abroad. Dani carried the ones for Kimundo from Israel.

See [Power Quality Varies Within One Village](../findings/power-quality-varies-within-one-village.md).

### Effects on the work

- Daytime outages delayed site work that needed mains power.
- During the outage windows Vitali worked mostly at night, on software. This was one factor behind the decision to build remote administration first. See [decision 0002](../../ujima-product/decisions/0002-build-remote-admin-before-an-x86-port.md).

### What the electricity notes do not establish

- The announced works were a one-off project. These counts do not describe a normal year.
- The notes describe the area as a whole. They do not show how often each site loses power.

## Mobile internet

Observed by Vitali:

- In most places Airtel performed far better than Vodacom.
- Airtel offers unlimited packages for residents. The plan includes a 4G antenna at no extra cost.
- Speeds were 5 to 10 Mbps at Peace Matunda and 10 to 20 Mbps at Kimundo.

The speeds were measured with fast.com and with a few large downloads from a server that Vitali runs.

The unlimited package used at Kimundo costs 110,000 TZS per month.

State of the three sites at the end of the field work:

| Site | Internet |
|---|---|
| Kimundo | Connected, 10 to 20 Mbps, paid by the team |
| Nkoarisambu | The lab is not connected. The team will connect it once a content policy exists. The school has a data plan and a budget. |
| Peace Matunda | The computer room is not connected. |

**Interpretation (Vitali):** as of 2026 the connection in this community is solid and usable, but an unlimited package is still very expensive for local residents.

This updates earlier evidence. In 2023 the connection at Peace Matunda was too slow and expensive for normal use. See [Connectivity Is an Operational System](../findings/connectivity-is-an-operational-system.md).

## Hardware supply

Observed by the team while buying equipment in Arusha:

- Local supply of computer hardware is still a problem.
- 512 GB SD cards were not found for less than about USD 250. The largest card readily available was 256 GB.
- Some shops accept only cash or M-Pesa.
- The two hardest items to obtain were Raspberry Pi 5 V power supplies and micro-HDMI adapters.
- USB-to-Ethernet adapters were found only with a USB-C plug.
- Gadgetronix does not sell the 4 GB Raspberry Pi 5. Its lead time for the models it does sell is 3 to 5 days.
- AliExpress shipping takes about one month.

What the team did:

- Monitors and the UPS for Kimundo were bought from two local shops, Gadgetronix and Sound and Vision.
- The computers, power supplies, router, and micro-HDMI adapters were brought from Israel. Vitali brought 15 HDMI-to-micro-HDMI adapters and Dani brought 10 more. Spares were left at the sites.

**Interpretations (Vitali):**

- Adapters are a better choice than dedicated micro-HDMI cables, because standard HDMI cables are common locally. See [Replaceable Parts Should Be Common Locally](../findings/replaceable-parts-should-be-common-locally.md).
- AliExpress is still the best source despite the shipping time.
- The second-hand laptop market is probably an interesting option. See the [product idea](../../ujima-product/ideas/second-hand-x86-laptops.md).

## Prices recorded in 2026

These are prices the team paid or was quoted. They are evidence, not planning ranges. Planning ranges are in the [unit cost model](../unit-cost-model.md).

| Item | Price recorded | Approximate USD | Source and notes |
|---|---:|---:|---|
| Raspberry Pi 500, with 32 GB SD card | 380 NIS | 120 | Bought in Israel before the 2026 price increases |
| ThinkVision S24i-30 23.8-inch monitor | 400,000 TZS | 150 | [Sound and Vision](https://soundandvision.co.tz/product/thinkvision-s24i-30-23-8-inch-monitor/); listed at 399,000 TZS including VAT on 2026-09-29 |
| BX1200MI-MS UPS | 400,000 TZS | 150 | Bought locally |
| OpenWrt One router | List price | | Bought from the manufacturer's official shop on AliExpress |
| 4G antenna | Free | 0 | Supplied with the Airtel plan |
| Airtel unlimited internet | 110,000 TZS per month | 40 | Package used at Kimundo |
| Raspberry Pi 5, 8 GB | 850,000 TZS plus VAT | 310 to 320 | Gadgetronix quote |
| Raspberry Pi 5, 16 GB | 1,299,000 TZS plus VAT | 470 to 490 | Gadgetronix quote |

All prices are per unit. Vitali supplied the USD figures for the Raspberry Pi 500, the monitor, the UPS, and the internet package. The two Gadgetronix rows are converted at the same implied rate of about 2,700 TZS per USD and exclude VAT.

Raspberry Pi raised its prices twice in 2026 because of the cost of memory. On 2026-04-01 the Raspberry Pi 500 rose by USD 50, the 4 GB Raspberry Pi 5 by USD 25, and the 8 GB model by USD 50. An earlier increase on 2026-02-02 added USD 15 to 4 GB models and USD 30 to 8 GB models. Sources: Raspberry Pi announcements of [2026-02-02](https://www.raspberrypi.com/news/more-memory-driven-price-rises/) and [2026-04-01](https://www.raspberrypi.com/news/a-new-3gb-raspberry-pi-4-for-83-75-and-more-memory-driven-price-increases/).

## Unknowns

Nobody on the team knows these yet. Each needs measurement or observation on site.

- How often each individual site loses power
- The cause of the flicker near the Kimundo lab
- Whether the measured internet speeds hold when a full room is in use

## Related records

- [Peace Matunda inspection, 2026-07-27](../field-notes/2026/2026-07-27-peace-matunda-inspection.md)
- [Kimundo installation, 2026-08-11 to 2026-09-18](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [Nkoarisambu UjimaOS demonstration, 2026-09-06](../field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md)
- [Nkoarisambu UjimaOS installation, 2026-09-13](../field-notes/2026/2026-09-13-nkoarisambu-ujimaos-installation.md)
