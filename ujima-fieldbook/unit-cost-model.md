---
type: cost-model
status: provisional
currency: USD
last_updated: 2026-09-30
---

# Unit Cost Model

This page estimates what a small team should expect to pay for a similar room.

Prices are rounded into ranges because supplier discounts, exchange rates, shipping, availability, and local sourcing vary.

The prices the team actually paid or was quoted in 2026 are recorded in the [2026 region notes](region/2026-general-notes.md). This page turns them into planning ranges.

## Per-workstation Planning Ranges

| Component | Practical range | Basis |
|---|---:|---|
| 24-inch monitor | USD 140-160 | Confirmed in 2026: the Kimundo monitors cost about USD 150 each in Arusha. |
| Wireless keyboard and mouse set | USD 15-25 | Planning estimate per workstation. |
| Raspberry Pi 500, 8 GB, with 32 GB SD card | USD 110-130 before the 2026 increases | Bought for about USD 120 each in Israel. Raspberry Pi has since raised its price; see below. |
| Raspberry Pi 5 4 GB board | USD 75-85 | Planning estimate from July 2026. |
| Raspberry Pi 5 case | USD 12-16 | Planning estimate. |
| Official 27 W USB-C power supply | USD 17-22 | Planning estimate. |
| 32 GB microSD card | USD 6-9 | Planning estimate for low-cost client storage. |
| Intel NUC J4005 barebone | USD 130-160 | Comparison estimate; RAM and storage are separate. |

A Raspberry Pi 5 client package - board, case, official power supply, and 32 GB microSD - is approximately **USD 110-130 before the monitor and peripherals**.

A complete Raspberry Pi workstation with a 24-inch monitor and wireless keyboard/mouse is approximately **USD 265-315**, excluding headphones, shared infrastructure, transport, and installation supplies.

A Raspberry Pi 500 workstation, as used at Kimundo, was approximately **USD 250-290** for the computer and the monitor at the prices the team paid. The Raspberry Pi 500 includes its keyboard and came with its SD card. The range excludes the mouse, the power supply, and the display adapter.

### 2026 price increases

Raspberry Pi raised its prices twice in 2026 because of the cost of memory:

| Product | Increase on 2026-02-02 | Increase on 2026-04-01 |
|---|---:|---:|
| Raspberry Pi 5, 4 GB | USD 15 | USD 25 |
| Raspberry Pi 5, 8 GB | USD 30 | USD 50 |
| Raspberry Pi 500 | Affected; amount not stated | USD 50 |

Sources: Raspberry Pi announcements of [2026-02-02](https://www.raspberrypi.com/news/more-memory-driven-price-rises/) and [2026-04-01](https://www.raspberrypi.com/news/a-new-3gb-raspberry-pi-4-for-83-75-and-more-memory-driven-price-increases/).

The team bought its Raspberry Pi 500 computers before these increases. A team buying now should expect to pay more than the range in the table.

### Where the hardware is bought matters

The ranges above assume that Raspberry Pi hardware is bought abroad and carried in. Buying it locally costs far more. In 2026 Gadgetronix in Arusha quoted about USD 310 to 320 before VAT for an 8 GB Raspberry Pi 5 and about USD 470 to 490 before VAT for a 16 GB model, with a lead time of 3 to 5 days. It does not sell the 4 GB model.

Power supplies and micro-HDMI adapters for the Raspberry Pi were the hardest items to find locally and were brought from abroad. The team does not use locally bought power supplies. See [Replaceable Parts Should Be Common Locally](findings/replaceable-parts-should-be-common-locally.md).

## Shared Room-Level Items

These costs vary more than client costs and should normally be shown as allowances rather than exact unit prices:

- consumer Wi-Fi router,
- power strips and power adapters,
- HDMI and display adapters,
- cables and cable-management supplies,
- headphones or speakers,
- local content storage,
- local content or file server,
- printer,
- internet connection,
- and backup-power equipment.

Two room-level prices were recorded in 2026:

| Item | Practical range | Basis |
|---|---:|---|
| Small room UPS | USD 140-160 | The UPS bought for Kimundo cost about USD 150. In a test it ran eight workstations and the network for about 15 minutes. |
| Unlimited mobile internet | USD 35-45 per month | The Airtel package used at Kimundo costs about USD 40 per month. |

Internet is a running cost. It continues for as long as the room is open, and someone has to pay it. At Kimundo the team pays, with six months prepaid.

Backup power can dominate the infrastructure budget and is highly site-specific. It should not be folded into a generic per-workstation number.

The deployments illustrate why:

- **Peace Matunda, 2023:** electricity was extremely unreliable, including an approximately 72-hour regional outage during the installation period. The team bought a large UPS because it was the fastest deployable option. Solar was not attempted because the team lacked the necessary field experience and installation time. In 2026 that UPS no longer worked, and the room was running without it.
- **Nkoarisambu, 2024:** grid reliability had improved substantially, so the team dropped the room-level UPS entirely.
- **Kimundo, 2026:** the team installed a small UPS for the whole room. According to Vitali, that part of the village has more power trouble than the area of the other two sites, and the team wants to learn whether a UPS is needed. This corresponds to scenario 2 below.

A reusable budget should therefore show power resilience as a separate scenario:

1. no backup power, but clean recovery after outages;
2. short-duration UPS support;
3. extended UPS or battery support; or
4. solar and battery infrastructure.

The software and local server should tolerate abrupt power loss in every scenario. The decision to keep a room operating during an outage belongs to the site infrastructure plan, not the baseline workstation specification.

The team does not yet have evidence for choosing between these scenarios. See [Power Quality Varies Within One Village](findings/power-quality-varies-within-one-village.md).

## Storage Planning

Client boot media and local content storage should be planned separately:

- Raspberry Pi clients can be modeled with 32 GB microSD cards unless the application image or local persistence requirement grows.
- Peace Matunda later used a 512 GB SD card for a dedicated local content server.
- Nkoarisambu used a 1 TB external drive with its separate local content and file server.

The content-server storage number should be driven by the selected offline materials and local file-sharing plan, not by the workstation count alone.

Large cards should be bought before travelling. In 2026, 512 GB SD cards were not found in Arusha for less than about USD 250, and 256 GB was the largest size readily available.

## 2026 Planning Implication

The team does not want UjimaOS to require a high-memory device merely because development hardware is comfortable. Current pricing and availability make memory capacity a material cost constraint.

The working product target is therefore:

- test **2 GB RAM** as a realistic minimum supported configuration,
- treat **4 GB RAM** as preferred where price and availability permit,
- and measure actual application and local-AI requirements before raising the baseline.

This is a product target, not yet a validated performance result. As of 2026-09-29 the 2 GB test has not been done.
