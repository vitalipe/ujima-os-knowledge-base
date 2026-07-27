---
type: finding
status: provisional
confidence: medium
last_updated: 2026-07-27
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

## What this does not establish

The evidence does not establish that internet at Nkoarisambu is inherently unusable or that any specific router, modem, server, or other device is broken.

## Product implication

Offline operation should remain a complete mode rather than a degraded fallback. Connectivity support should inspect and communicate the full chain instead of reporting only whether a data plan exists.

## Evidence links

- [`../sites/peace-matunda/2023-installation.md`](../sites/peace-matunda/2023-installation.md)
- [`../sites/nkoarisambu/2026-current-condition.md`](../sites/nkoarisambu/2026-current-condition.md)
- [`../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md`](../field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md)
- [`../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md`](../field-notes/2026/2026-07-24-nkoarisambu-ltsp-room-inspection.md)
