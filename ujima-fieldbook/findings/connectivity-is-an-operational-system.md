---
type: finding
status: provisional
confidence: medium
last_updated: 2026-09-30
---

# Connectivity Is an Operational System, Not a Subscription

## Finding

A mobile-data plan alone does not guarantee usable internet access. Reception, equipment, network topology, power, and local troubleshooting form one operational chain that must be inspected before a failure is diagnosed.

## Evidence

- Peace Matunda's proxy and ad-blocking experiment did not overcome slow and expensive connectivity in 2023.
- Nkoarisambu staff reported an unlimited cellular-data plan and poor reception.
- Internet was directly observed to be unavailable in both Nkoarisambu computer rooms on 2026-07-22.
- The LTSP client network used wired Ethernet, while the team's Raspberry Pi/Ubuntu installation used Wi-Fi.
- Staff reported that both rooms had internet access previously.
- On 2026-07-24, a teacher had brought a personal portable Airtel Wi-Fi router, while a second Airtel router was connected to the LTSP server by Ethernet and was reported not to provide internet.
- The current topology and failure cause were not verified.

Evidence added from the rest of the 2026 field work:

- Vitali observed that Airtel performed far better than Vodacom in most places in the area.
- Airtel offers unlimited packages for residents. Speeds were 5 to 10 Mbps at Peace Matunda and 10 to 20 Mbps at Kimundo, measured with fast.com and a few large downloads.
- The Kimundo lab has working internet for eight workstations. Its chain is a 4G antenna, a router with traffic shaping, and Wi-Fi.
- The unlimited package at Kimundo costs 110,000 TZS per month. Vitali considers that very expensive for local residents. The team pays, and six months are prepaid.
- The Nkoarisambu lab is not connected, although the school has a data plan and a budget. The team will connect it once a content policy exists, because it is a school.
- The Peace Matunda computer room is not connected.

The 2026 evidence adds two links to the chain. One is payment: at Kimundo the connection works because someone outside the community pays for it, and what happens after the prepaid period is not decided. The other is policy: at the school, a usable connection is held back until the team and the school have agreed what it may be used for.

## What this does not establish

The evidence does not establish that internet at Nkoarisambu is inherently unusable or that any specific router, modem, server, or other device is broken.

The Kimundo evidence does not establish how the connection performs when all eight workstations are in use, or how reliable it is over months. The room opened on 2026-09-18, the day the field work ended.

## Product implication

Offline operation should remain a complete mode rather than a degraded fallback. Connectivity support should inspect and communicate the full chain instead of reporting only whether a data plan exists.

Kimundo currently depends on its connection more than this implication intends. It has no local content library, and its early users all used the web browser. See the [Kimundo installation note](../field-notes/2026/2026-09-04-kimundo-installation.md).

## Evidence links

- [`../sites/peace-matunda/2023-installation.md`](../sites/peace-matunda/2023-installation.md)
- [`../sites/nkoarisambu/2026-current-condition.md`](../sites/nkoarisambu/2026-current-condition.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md`](../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md)
- [`../field-notes/2026/2026-09-04-kimundo-installation.md`](../field-notes/2026/2026-09-04-kimundo-installation.md)
- [`../sites/kimundo/2026-installation.md`](../sites/kimundo/2026-installation.md)
- [`../region/2026-general-notes.md`](../region/2026-general-notes.md)
