---
type: finding
status: provisional
confidence: medium
last_updated: 2026-07-21
---

# Central Services Need Appliance-Level Recovery

## Finding

A local content and file server can become a silent single point of failure when local staff cannot diagnose or restore it.

## Evidence

- The Nkoarisambu client computers remained operational after two years.
- The separate Raspberry Pi content and SMB server was no longer operational.
- Offline content and shared file distribution disappeared with it.
- The school purchased a Windows computer and attempted to recreate file sharing.

## Unknown

The original server's failure mode has not yet been diagnosed.

## Product implication

A future local server should expose obvious health status, recover after power loss, and be replaceable or restorable without command-line expertise.

## Evidence links

- [`../sites/nkoarisambu/2024-installation.md`](../sites/nkoarisambu/2024-installation.md)
- [`../sites/nkoarisambu/2026-current-condition.md`](../sites/nkoarisambu/2026-current-condition.md)
