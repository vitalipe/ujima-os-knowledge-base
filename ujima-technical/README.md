# UjimaOS Technical Knowledge

This section contains implementation details separated from the field record and general product reasoning.

## Structure

- [`pre-ujima-systems/`](pre-ujima-systems/README.md) — technical notes about the 2023–2024 installations
- [`architecture/`](architecture/README.md) — UjimaOS architecture
- [`operations/`](operations/README.md) — installation, recovery, diagnosis, and maintenance procedures

Technical documents should link to the field problem or product requirement they address.

## Source code

UjimaOS is developed in a separate public repository: [`vitalipe/ujima-os`](https://github.com/vitalipe/ujima-os).

- [README](https://github.com/vitalipe/ujima-os/blob/master/README.md) — repository layout, build commands, and disk layout
- [CHANGELOG](https://github.com/vitalipe/ujima-os/blob/master/CHANGELOG.md) — what each tagged release shipped
- [Tags](https://github.com/vitalipe/ujima-os/tags) — release versions; the git tag is the only source of version truth

The two repositories have different jobs. The code repository records what UjimaOS does. This knowledge base records the field evidence, product reasoning, and design decisions behind it.

The code is licensed under the Mozilla Public License 2.0 in its own repository. This repository's [`LICENSE.md`](../LICENSE.md) does not apply to it.

## Releases in the field

As of 2026-09-18, the Kimundo lab runs UjimaOS v0.5.2 and the Nkoarisambu lab runs v0.5.0. How each release was installed is recorded in [`operations/2026-field-installs-and-upgrades.md`](operations/2026-field-installs-and-upgrades.md).

UjimaOS runs on the Raspberry Pi 5 and Raspberry Pi 500 only. See [`architecture/platform-support.md`](architecture/platform-support.md).
