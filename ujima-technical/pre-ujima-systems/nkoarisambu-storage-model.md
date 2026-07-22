---
type: technical-history
status: incomplete
last_updated: 2026-07-21
---

# Nkoarisambu 2024 Storage Model

Each Ubuntu client exposed:

1. a shared directory backed by SMB from the local Raspberry Pi server,
2. a local persistent directory stored on a separate partition,
3. and a resettable home environment restored at boot.

## Intended model

```text
shared network files
+ persistent local files
+ disposable user environment
```

## Missing details

- mount paths,
- SMB configuration,
- authentication model,
- persistent partition format and size,
- user-interface presentation,
- and behaviour when the server was unavailable.

## Field consequence

When the server failed, shared file distribution disappeared and teachers moved content using USB drives.
