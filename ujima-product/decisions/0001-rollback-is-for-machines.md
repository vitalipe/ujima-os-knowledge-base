---
type: product-decision
status: accepted
date: 2026-07-24
last_updated: 2026-09-29
---

# Rollback Is for Machines

Provenance: design brainstorm between Vitali and Claude (Fable 5), 2026-07-24.

## Context

The A/B update model makes "rollback" ambiguous between two jobs:

1. surviving a defective update, such as a boot loop or dead agent, through automatic `tryboot` fallback within minutes of flashing;
2. undoing a working update that a human dislikes days or weeks later.

App storage, admin-panel vocabulary, and update behavior depend on which job the product supports.

A/B updates exist to prevent a remote update from disabling a fleet. Local administrators should not need to understand slot identity or choose between system slots. This decision applies the product principles of [stability before feature quantity and recovery without technical staff](../principles.md).

## Field evidence

- Nkoarisambu staff explicitly reported that stability is more important than comfort or additional features. See the [July 2026 current-condition snapshot](../../ujima-fieldbook/sites/nkoarisambu/2026-current-condition.md).
- Earlier recovery work showed that procedures requiring local operators to use Clonezilla were too complex. See [Automatic Reset Protects Stability but Can Destroy Work](../../ujima-fieldbook/findings/automatic-reset-protects-stability-but-can-destroy-work.md).

These observations support automatic recovery that preserves a usable machine without requiring an administrator to reason about slots.

## Alternatives

### Human-facing rollback

Expose rollback as an undo action for administrators.

Rejected because it would keep the two slots divergent for days or weeks, extending the period in which app compatibility differs between slots. It would also expose a slot-shaped mental model to administrators.

## Decision

Rollback serves machine recovery only: automatic `tryboot` fallback after a failed boot. Human undo is not a product feature.

Recovery from a disliked but working update uses a replacement update pack delivered over sneakernet. A pack containing an older system version follows the ordinary update path and receives no separate rollback workflow.

## Consequences

- The admin surface never mentions slots, rollback, or undo.
- App storage can treat apps as slot-independent cargo. See [App Storage Across A/B Slots and System Rollback](../../ujima-technical/architecture/app-storage-and-ab-rollback.md).
- The product does not preserve arbitrary historical app states for human-directed undo.
- A sneakernet downgrade pack is an ordinary update, not a special recovery mode.

## Validation plan

Record automatic rollback events locally once the admin panel ships, and collect the counters through the offline maintenance or update exchange.

Review one school term of field data for evidence of demand for human undo. If that demand appears, revisit the per-slot and versioned-app storage alternatives needed to support app-level undo.

## Status of the validation plan, 2026-09-29

The decision is unchanged. This note records what has happened since.

- The administration surface shipped in v0.4.0 as the Console.
- The first A/B update on deployed machines took place at Kimundo on 2026-09-17. No machine failed its trial boot. See the [2026 installs and upgrades record](../../ujima-technical/operations/2026-field-installs-and-upgrades.md).
- v0.5.2 added an update from a USB stick that starts the new version behind a screen asking whether to keep it or go back. That screen gives a person a choice during the trial boot. Whether this fits the decision that human undo is not a feature has not been discussed.
- No recording of rollback events was found in the v0.5.2 source or changelog. The validation plan has not started.
