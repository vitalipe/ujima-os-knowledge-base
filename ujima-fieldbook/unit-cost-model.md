---
type: cost-model
status: provisional
currency: USD
last_updated: 2026-07-21
---

# Unit Cost Model

This page estimates what a small team should expect to pay for a similar room.

Prices are rounded into ranges because supplier discounts, exchange rates, shipping, availability, and local sourcing vary.

## Per-workstation Planning Ranges

| Component | Practical range | Basis |
|---|---:|---|
| 24-inch monitor | USD 140-160 | Planning estimate for local sourcing in Arusha. |
| Wireless keyboard and mouse set | USD 15-25 | Planning estimate per workstation. |
| Raspberry Pi 5 4 GB board | USD 75-85 | Planning estimate for the 4 GB client baseline. |
| Raspberry Pi 5 case | USD 12-16 | Planning estimate. |
| Official 27 W USB-C power supply | USD 17-22 | Planning estimate. |
| 32 GB microSD card | USD 6-9 | Planning estimate for low-cost client storage. |
| Intel NUC J4005 barebone | USD 130-160 | Comparison estimate; RAM and storage are separate. |

A Raspberry Pi 5 client package - board, case, official power supply, and 32 GB microSD - is approximately **USD 110-130 before the monitor and peripherals**.

A complete Raspberry Pi workstation with a 24-inch monitor and wireless keyboard/mouse is approximately **USD 265-315**, excluding headphones, shared infrastructure, transport, and installation supplies.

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
- and backup-power equipment.

Backup power can dominate the infrastructure budget and is highly site-specific. It should not be folded into a generic per-workstation number.

The first two deployments illustrate why:

- **Peace Matunda, 2023:** electricity was extremely unreliable, including an approximately 72-hour regional outage during the installation period. The team bought a large UPS because it was the fastest deployable option. Solar was not attempted because the team lacked the necessary field experience and installation time.
- **Nkoarisambu, 2024:** grid reliability had improved substantially, so the team dropped the room-level UPS entirely.

A reusable budget should therefore show power resilience as a separate scenario:

1. no backup power, but clean recovery after outages;
2. short-duration UPS support;
3. extended UPS or battery support; or
4. solar and battery infrastructure.

The software and local server should tolerate abrupt power loss in every scenario. The decision to keep a room operating during an outage belongs to the site infrastructure plan, not the baseline workstation specification.

## Storage Planning

Client boot media and local content storage should be planned separately:

- Raspberry Pi clients can be modeled with 32 GB microSD cards unless the application image or local persistence requirement grows.
- Peace Matunda later used a 512 GB SD card for a dedicated local content server.
- Nkoarisambu used a 1 TB external drive with its separate local content and file server.

The content-server storage number should be driven by the selected offline materials and local file-sharing plan, not by the workstation count alone.

## 2026 Planning Implication

The team does not want UjimaOS to require a high-memory device merely because development hardware is comfortable. Current pricing and availability make memory capacity a material cost constraint.

The working product target is therefore:

- test **2 GB RAM** as a realistic minimum supported configuration,
- treat **4 GB RAM** as preferred where price and availability permit,
- and measure actual application and local-AI requirements before raising the baseline.

This is a product target, not yet a validated performance result.
