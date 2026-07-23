---
type: deployment
site: nkoarisambu
date: 2024-07
status: historical
ujimaos: false
last_updated: 2026-07-22
---

# Nkoarisambu 2024 Installation

## Client workstations

- 10 Raspberry Pi 5 computers
- Ubuntu
- 24-inch monitors
- Wireless USB keyboards and mice
- Headphones
- Wi-Fi networking

The wireless peripheral choice and automatic home-directory reset were carried over from lessons learned at Peace Matunda.

## Power strategy

Grid reliability had improved substantially by 2024 compared with the conditions encountered in 2023. The team therefore did not deploy a room-level UPS at Nkoarisambu.

This reduced cost and complexity, but it did not make outages irrelevant: a regional outage in July 2026 still prevented planned classroom sessions. The design goal is therefore to recover cleanly after power loss, while treating continuous operation during an outage as a separate site-specific infrastructure decision.

## Local content and file server

A separate Raspberry Pi with a 1 TB external hard drive provided:

- Kiwix content,
- offline Wikipedia,
- PhET simulations,
- other educational material,
- content obtained from [Reneal International Education Outreach](https://reneal.org/) with permission,
- a simple internal web portal,
- and SMB file sharing.

## Client storage model

Each client exposed:

1. a `share` directory backed by SMB from the local server, and
2. persistent `Downloads` and `Documents` directories mounted from a separate client partition.

The ordinary home-directory state was reset to a clean copy during boot. The mounted `Downloads` and `Documents` directories were preserved across reboots.

## Nearby LTSP classroom

During the installation, the team encountered an existing LTSP classroom associated with [Reneal International Education Outreach](https://reneal.org/). Reneal staff were helpful during a video call and permitted reuse of selected content.

The system and logistics were impressive to the team. No broad comparison is made here because the team did not operate that system.

## Related media

- [`../../media/2024/nkoarisambu/`](../../media/2024/nkoarisambu/)
