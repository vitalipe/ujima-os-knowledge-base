---
type: architecture
status: accepted
date: 2026-07-24
last_updated: 2026-09-30
---

# App Storage Across A/B Slots and System Rollback

Provenance: design brainstorm between Vitali and Claude (Fable 5), 2026-07-24.

The design below is unchanged from 2026-07-24. A comparison with the shipped code was added on 2026-09-29 under [Implementation status](#implementation-status).

Target milestone: UjimaOS v0.3. Items assigned to later milestones are committed design but are not part of the v0.3 implementation.

## Problem

UjimaOS v0.3 introduces the per-app-directory catalog: one `app.edn` file per directory, identity by directory name, and a frozen metadata format. Apps need a home on disk, and the A/B update model raises the question of what happens to them when the system falls back to the older slot.

Two problems must remain separate:

1. **Rollback visibility:** does anyone know that the machine reverted?
2. **App compatibility:** can the booted slot validate and run an app stored in UJSTORE?

Rollback is only one cause of app incompatibility. A bad pack or half-written directory can produce the same state. The design therefore handles compatibility as a general catalog concern and treats rollback visibility separately.

The motivating product requirement is [0001 - Rollback Is for Machines](../../ujima-product/decisions/0001-rollback-is-for-machines.md). Rollback provides automatic machine recovery through `tryboot` fallback; human undo is not a feature. Slot divergence therefore needs to exist only during the short pending-`tryboot` window.

## Terminology

- **System slot:** one of the two bootable system images in the A/B update model.
- **Built-in app:** an app directory baked into a system image.
- **UJSTORE:** writable persistent storage shared by both system slots.
- **Addon:** an app directory installed in UJSTORE.
- **Shadowing:** a valid UJSTORE app with the same directory name as a built-in app taking precedence over that built-in version.
- **Desired app set:** the addons and shadows present in UJSTORE.
- **Effective app set:** the valid union of built-in and UJSTORE apps derived by the running slot.

## Field evidence

- UjimaOS must tolerate power loss during updates. The Peace Matunda installation coincided with a regional outage lasting approximately 72 hours. See the [Peace Matunda 2023 installation](../../ujima-fieldbook/sites/peace-matunda/2023-installation.md).
- Nkoarisambu staff explicitly prioritized stability over comfort or additional features. See the [July 2026 current-condition snapshot](../../ujima-fieldbook/sites/nkoarisambu/2026-current-condition.md).

Any design that performs a long, unguarded copy over the only known-good system slot is therefore unacceptable.

## Design assumption

Vitali estimates from field experience that roughly 90% of future custom apps will be web apps or links, while binary apps will most likely come from technical users. This is an interpretation, not a measured field finding. Web apps and links are expected to encounter slot incompatibility less often than binary apps.

## Model

Apps are slot-independent cargo organized in two tiers.

### Baked canon

The core library app set is baked into the system image as per-app directories. Every slot, including one used after fallback, boots with a complete working library. System upgrades never depend on free space in UJSTORE.

Built-in apps cannot be uninstalled. Their removal path is a later system image.

### Shared addon tree

Admin-installed apps live in one flat tree in UJSTORE, with the working mount path `/ujima/apps/<name>/`. There are no per-slot app directories.

The app directory is the unit of storage and mutation: `app.edn`, app content, and icon move together. Installation and removal operate on the whole directory, and the complete app can be transported as one tar archive over sneakernet.

### Union catalog

The running slot resolves each directory name according to both the built-in and UJSTORE entries:

| Built-in entry | UJSTORE entry | Result |
|---|---|---|
| present | absent | use built-in |
| present or absent | present and valid | use UJSTORE |
| present | present and invalid | use built-in; log invalid UJSTORE entry |
| absent | present and invalid | omit app; log invalid UJSTORE entry |

Validity means that the app passes the running slot's validation rules for its app kind.

The invalid-shadow-falls-back-to-built-in rule deliberately differs from plain skip-and-log behavior: a broken shadowing upgrade degrades to the baked version rather than removing the app.

### Desired and effective state

UJSTORE records the desired addon and shadowing set. Each boot derives its own effective app set by applying catalog resolution and per-kind validation. Derived catalog state is never written back to disk. This follows the same principle as the settings model.

### Validity and visibility

Validity and visibility are separate axes:

- validity is computed by each boot from app contents and compatibility;
- visibility is system policy, represented by an admin-gated hidden-set setting distributed by fanout.

Profiles such as child and adult machines use visibility policy rather than filesystem masking. The causes, admin-panel messages, and remedies for invalid and hidden apps remain separate.

### Admin surface

Every app can be hidden or shown. A shadowed built-in app also offers **Use built-in version**, which deletes the UJSTORE directory so catalog resolution falls back to the baked copy.

The interface does not use **downgrade** or, for built-in apps, **uninstall**. It never exposes slot identity.

There is no on-device diagnosis that labels an app failure as a downgrade-compatibility problem. A teacher reports the visible failure to an administrator, while locally recorded diagnostics and telemetry can be carried back through sneakernet. Automatic system rollback events may still be logged separately for the validation plan in decision 0001.

## Rejected alternatives

1. **Per-slot app trees in UJSTORE, including self-contained and metadata-only variants.** Rejected because they double addon storage, require a seed-copy step on every system update, create ambiguity about which slot received an installation, and allow a full UJSTORE partition to block a system upgrade.
2. **Clone after confirmation.** After `tryboot` confirms the new slot, copy it over the old one. This would make the fallback slot identical to the active slot, but a blackout during the copy could corrupt the only remaining known-good slot.
3. **Content-addressed storage with per-slot link views.** Rejected because it would require reimplementing an ostree- or Nix-like model in Babashka, including reference-counted garbage collection, enforced immutability, and atomic tree changes, to obtain deduplication already provided by a single shared tree.
4. **Empty-directory masking for hidden apps.** Superseded by the profile hidden-set. Maintaining both would duplicate policy and make an empty or half-written app directory ambiguous. Under the accepted model, such a directory has one meaning: a broken write.
5. **Versioned app directories or app-level undo.** Rejected because there is no field demand and the model adds storage cost. Revisit only if the telemetry from decision 0001 shows demand.

## Consequences

- The v0.3 catalog scan reads both the built-in tree and UJSTORE tree from the start, even while the UJSTORE tree is empty. Adding user-installed apps later changes the arrival path, not catalog resolution.
- Catalog scanning reads and never writes. It performs no automatic repair or cleanup. Mutation occurs only in token-authorized install and remove paths.
- There is no `apps.edn` index; the directory scan is the catalog.
- App directories are replaced whole through write-then-rename and are never edited in place. This preserves the rule that an invalid directory represents a broken write, including after power loss.
- A sneakernet downgrade pack is best-effort for addons, and the admin-panel text must state that limitation.
- Known v0.3 limitation: the `readelf` `NEEDED`-set lint cannot detect glibc symbol-version mismatches because AppImages do not bundle glibc. A too-new addon may pass lint and fail at launch. A Chromium major-version change that breaks an older web-app bundle is similarly undetectable. **Use built-in version** recovers shadowed apps in both cases.

## Deferred work

- User-install arrival path, including pack format, token gating, and disk-full refusal text: UjimaOS v0.4 with the admin panel.
- Profile hidden-set: UjimaOS v0.3.
- Validation-result cache keyed by `(slot-version, app-hash)`: only if measurement shows that the boot-time validation sweep is too slow.

## Implementation status

Checked against the UjimaOS v0.5.2 source on 2026-09-29. This section compares the design with the code. It does not change the design.

### Matches the design

- The catalog is the union of two trees, scanned at boot. See [`runtime/config/ujimad.edn`](https://github.com/vitalipe/ujima-os/blob/v0.5.2/runtime/config/ujimad.edn).
- An app in storage overrides a built-in app with the same directory name.
- An invalid app directory is skipped and logged. An invalid app in storage therefore does not hide the built-in version. See [`loader.clj`](https://github.com/vitalipe/ujima-os/blob/v0.5.2/runtime/src/ujima/desktop/app/catalog/loader.clj).
- There is no `apps.edn` index. The directory scan is the catalog.
- The scan reads and does not write.

### Differs from the design

- **Paths.** The design gives `/ujima/apps/<name>/` as the working path of the addon tree. In the code, `/ujima/apps` holds the built-in apps and `/ujima/storage/apps` holds the addons.

### Not found in v0.5.2

- **Hidden-set.** The design schedules an admin-gated hidden-set for v0.3. No such setting was found. An app can declare `hidden` in its own `app.edn`, and the runtime uses that flag to show the Console only while an admin USB stick is inserted. See [`app.clj`](https://github.com/vitalipe/ujima-os/blob/v0.5.2/runtime/src/schema/ujima/app.clj).
- **Addon install path.** The design schedules it for v0.4 with the admin panel. The Console's Update page, added in v0.5.2, installs system packs. No path for installing an app was found.
- **Use built-in version.** No such admin action was found.
- **The `readelf` lint.** No such check was found.

"Not found" means that a search of the source and the changelog did not find it. It does not mean the team has dropped it.

### Field evidence since the design

The first A/B update on deployed machines took place at Kimundo on 2026-09-17, and no machine failed its trial boot. See the [2026 installs and upgrades record](../operations/2026-field-installs-and-upgrades.md).

No addon apps have been installed at either UjimaOS site. The addon tree has not yet been used in the field.
