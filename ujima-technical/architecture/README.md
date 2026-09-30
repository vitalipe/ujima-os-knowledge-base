# UjimaOS Architecture

Place architecture documents here.

Each document should link to the field evidence or product requirement that motivates it. Avoid mixing speculative product ideas with committed implementation.

The implementation lives in the [`vitalipe/ujima-os`](https://github.com/vitalipe/ujima-os) repository. Documents here record design reasoning; the shipped behavior of each release is recorded in that repository's [CHANGELOG](https://github.com/vitalipe/ujima-os/blob/master/CHANGELOG.md).

## Documents

- [`app-storage-and-ab-rollback.md`](app-storage-and-ab-rollback.md) - define built-in and shared app storage across A/B system slots. Includes a comparison with the v0.5.2 code.
- [`platform-support.md`](platform-support.md) - Raspberry Pi 5 and Raspberry Pi 500 only; why the x86 port is deferred.

A document that describes UjimaOS behavior should name the release it was checked against, because a design can drift from the shipped code.
