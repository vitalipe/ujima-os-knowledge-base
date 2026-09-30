---
type: product-decision
status: accepted
date: 2026-07-28
date_basis: right after the v0.3.0 release of 2026-07-28, and before v0.4.0
last_updated: 2026-09-30
---

# Build Remote Administration Before an x86 Port

Provenance: recorded on 2026-09-29 from Vitali's account of a team discussion. The discussion took place right after the release of v0.3.0 on 2026-07-28.

## Context

After the Peace Matunda inspection on 2026-07-27, the team had two candidates for the next piece of work:

1. port UjimaOS to x86, so that it could run on Peace Matunda's Intel NUCs and on other x86 hardware;
2. build administration features for a room of machines, aimed at what the Nkoarisambu teachers had described.

UjimaOS runs only on the Raspberry Pi 5 and Raspberry Pi 500.

## Field evidence

- In July 2026, Nkoarisambu teachers distributed files by carrying a USB drive to each workstation. See the [first return visit](../../ujima-fieldbook/field-notes/2026/2026-07-20-nkoarisambu-first-return.md).
- The teachers wanted to present material to the whole class and wanted more structured lessons. See the [classroom observation](../../ujima-fieldbook/field-notes/2026/2026-07-22-nkoarisambu-classroom-observation.md).
- Nobody asked for remote administration by name. Treating these needs as a case for remote administration is Vitali's interpretation.
- Peace Matunda's existing Ubuntu system was in good condition, with all 10 workstations working. See the [inspection](../../ujima-fieldbook/field-notes/2026/2026-07-27-peace-matunda-inspection.md). There was no urgent reason to replace it.
- Daytime power outages, which began on 2026-07-30, pushed the team's work toward software. Vitali names them as one of the factors behind the work on v0.4.0. See the [2026 region notes](../../ujima-fieldbook/region/2026-general-notes.md).

## Alternatives

### Port to x86 first

Deferred. Vitali estimates that the main cost is not the port itself but maintaining two platforms for every new feature, at a time when the team is changing the product quickly. The full reasoning is in [Platform Support](../../ujima-technical/architecture/platform-support.md).

### Finish Kimundo first and use it as the demonstration

This was the original plan. The outages and the electrical work at Kimundo delayed it, so the demonstration for the school was built on spare boards instead.

## Decision

Build remote administration first, and defer the x86 port.

The result was released as UjimaOS v0.4.0 on 2026-08-25: a Console with a Circle app for a room of machines and a Setup app for one machine, opened by a USB admin token.

## Consequences

- Peace Matunda stays on its pre-UjimaOS Ubuntu system.
- Every UjimaOS room depends on Raspberry Pi hardware, with the supply problems recorded in [Replaceable Parts Should Be Common Locally](../../ujima-fieldbook/findings/replaceable-parts-should-be-common-locally.md).
- The idea of using [second-hand x86 laptops](../ideas/second-hand-x86-laptops.md) cannot be tested with UjimaOS until a port exists.
- The Nkoarisambu staff saw the administration features in a [demonstration](../../ujima-fieldbook/field-notes/2026/2026-09-06-nkoarisambu-ujimaos-demo.md) and asked for UjimaOS on all machines in their lab.
- File sharing, which Vitali considers the biggest unmet need of the teachers, is not part of this work. It is planned for v0.6.0.

## Validation plan

- Observe whether Nkoarisambu teachers use the Circle app and focus mode in real lessons. Reactions at a demonstration are not evidence of use.
- Revisit the x86 port when the feature set has stabilized. No version has been named.
