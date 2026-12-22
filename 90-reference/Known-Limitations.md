# Known limitations

These are source-level constraints developers should know before relying on a feature.

## Native data only

Core Curios Fabric scans only:

```text
curiosfabric/slots
curiosfabric/entities
```

`curios/slots` and `curios/entities` are read only when the Curios-family compatibility bridge is
installed. That bridge exists in the 1.20.1 and 1.21.1 compat builds; 26.1.2 compat is Trinkets-only.

## Empty validators still validate

`validators: []` does not disable validation. The slot falls back to
`curiosfabric:tag`. Use `curiosfabric:all` for an unrestricted slot.

## Entity tag references may be rejected on 1.20.1 and 1.21.1

Entity JSON has an intended `#namespace:tag` form, but those builds pass the leading `#` to
`ResourceLocation` parsing. Use direct entity IDs such as `minecraft:player` there. 26.1.2 strips
the prefix and supports entity tags.

## Data-provider copy helpers share builders on 1.20.1 and 1.21.1

On 1.20.1 and 1.21.1, `copySlot(newId, sourceId)` and `copyEntities(newId, sourceId)` reuse the
source builder instance. Use `createSlot`/`createEntities` when generated files must be configured
independently. 26.1.2 deep-copies the mutable builder state.

## Entrypoint location and `modifySlots`

`modifySlots` applies to builders created during the entrypoint create phase; it is not a
data-pack override. Use normal data-pack merge rules for JSON-defined slots.

26.1.2 has no `CuriosEntrypoint` in the public `api` tree. The Fabric lifecycle adapter is
`dev.arakiel.curiosfabric.common.extension.CuriosEntrypoint`; public slot presentation interfaces
remain available in `api.extensions`.

## Command parity

All maintained versions support:

```mcfunction
/curiosfabric replace <slot> <index> <player> with <item> [count]
```

The 1.20.1 `from block`, `from entity-vanilla`, and `from entity-curios` branches are not present
in the 1.21.1 and 26.1.2 command trees.

## Compatibility versioning

The bridge set is version-specific:

| Minecraft | Compat modules |
|---|---|
| 1.20.1 | Forge Curios, Accessories, Trinkets |
| 1.21.1 | NeoForge Curios, Accessories, Trinkets |
| 26.1.2 | Trinkets 4 |

Never install or copy compat classes across Minecraft versions.

## Trinkets defaults merge into fewer Curios slots

All compat builds map multiple Trinkets default paths onto one Curios default slot, including
`head/hat` and `head/face` to `head`, `chest/back` and `chest/cape` to `back`, the hand/offhand
rings to `ring`, and the hand/offhand gloves to `hands`.

Use the Curios slot ID for Curios data packs, tags, and inventory access. The reverse bridge lookup
keeps one representative Trinkets path for each Curios slot and is not a complete bijection; do not
use it to distinguish the original Trinkets paths.
