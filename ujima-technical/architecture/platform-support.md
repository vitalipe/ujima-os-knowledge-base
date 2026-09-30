---
type: architecture
status: accepted
date: 2026-07-28
date_basis: right after the v0.3.0 release of 2026-07-28, and before v0.4.0
checked_against: v0.5.2
last_updated: 2026-09-30
---

# Platform Support

Provenance: recorded on 2026-09-29 from Vitali's account of a team discussion, held right after the release of v0.3.0. The statements about the code were checked against the v0.5.2 source.

## Current state

UjimaOS runs on one platform: the Raspberry Pi 5, including the Raspberry Pi 500.

x86 is not supported. The team decided to defer an x86 port. The product side of that decision is in [decision 0002](../../ujima-product/decisions/0002-build-remote-admin-before-an-x86-port.md).

## Problem

Two things make x86 attractive:

- Peace Matunda runs on 10 Intel NUCs, which were all working on 2026-07-27. They cannot run UjimaOS. See the [inspection](../../ujima-fieldbook/field-notes/2026/2026-07-27-peace-matunda-inspection.md).
- Raspberry Pi hardware is hard to buy locally, and second-hand x86 laptops may be a practical alternative. See the [product idea](../../ujima-product/ideas/second-hand-x86-laptops.md).

## Why the port is deferred

These are Vitali's estimates and judgments. None of them has been measured.

1. **The cost is ongoing, not one-off.** Most of the work is not the port itself. It is maintaining two platforms for every new feature afterwards.
2. **The product is still changing quickly.** The team is moving fast to find what users need, and wants to keep that speed until the feature set has stabilized.
3. **x86 is a wide platform.** A Raspberry Pi is one board. x86 covers many machines. Linux removes about 99% of the hardware differences, and the remaining 1% is friction the team prefers to meet once the system is more mature.

## Groundwork already in the code

According to Vitali, the build process was rewritten between v0.3 and v0.5 to allow other platforms. The source supports this:

- The build command names its platform, as in `bb build rpi pack`. The note in the source that the platform determines the boot scheme dates from 2026-08-21, between v0.3.0 and v0.4.0.
- The build module describes what adding a platform takes: one build subtree, one pinned base image, and one boot scheme for disks. See [`tools/src/tools/cmd/build.clj`](https://github.com/vitalipe/ujima-os/blob/v0.5.2/tools/src/tools/cmd/build.clj).
- Base images are keyed by platform. Only `rpi` is defined. An `x86` entry exists as a commented placeholder whose source is undecided. See [`tools/src/tools/cmd/stage.clj`](https://github.com/vitalipe/ujima-os/blob/v0.5.2/tools/src/tools/cmd/stage.clj).
- Each built image records its platform in its build stamp.

The restructuring of the build is visible in the history as a series of changes between 2026-07-31 and 2026-08-21.

## Known platform-specific parts

These parts of v0.5.2 depend on the Raspberry Pi. The list comes from the public README and changelog and is not complete.

- **Boot slot selection and trial boot.** A/B updates use the Raspberry Pi firmware's `autoboot.txt` and its tryboot mechanism. Another platform needs its own boot scheme.
- **Machine naming.** The hostname is derived from the board's serial number.
- **Pinned boot files.** The build pins an initramfs captured from a Raspberry Pi.

## Consequences

- Peace Matunda stays on its pre-UjimaOS Ubuntu system.
- Every UjimaOS room depends on Raspberry Pi hardware and on the parts it needs. See [Replaceable Parts Should Be Common Locally](../../ujima-fieldbook/findings/replaceable-parts-should-be-common-locally.md).
- The comparison between a used x86 laptop and a Raspberry Pi can be tested with ordinary web applications, without a port.

## When to revisit

When the feature set has stabilized. No version has been named.

## Sources

- [UjimaOS README at v0.5.2](https://github.com/vitalipe/ujima-os/blob/v0.5.2/README.md)
- [UjimaOS changelog at v0.5.2](https://github.com/vitalipe/ujima-os/blob/v0.5.2/CHANGELOG.md)
