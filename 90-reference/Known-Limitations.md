# Known limitations

These are source-level constraints developers should know before relying on a feature.

## Native data only

Core Curios Fabric scans only:

```text
curiosfabric/slots
curiosfabric/entities
```

`curios/slots` and `curios/entities` are read only when the Curios-family compatibility bridge is
installed.

## Empty validators still validate

`validators: []` does not disable validation. The slot falls back to
`curiosfabric:tag`. Use `curiosfabric:all` for an unrestricted slot.

## Entity tag references may be rejected

Entity JSON has an intended `#namespace:tag` form, but current builds pass the leading `#` to
`ResourceLocation` parsing. Use direct entity IDs such as `minecraft:player` in current builds.

## Data-provider copy helpers share builders

`copySlot(newId, sourceId)` and `copyEntities(newId, sourceId)` currently reuse the source
builder instance. Use `createSlot`/`createEntities` when generated files must be configured
independently.

## `modifySlots` is not a data-pack override

On 1.21.1, `modifySlots` applies to builders created during the entrypoint create phase. To
combine with a data-pack-defined slot, use the normal data-pack merge rules.

## Command parity

Both versions support:

```mcfunction
/curiosfabric replace <slot> <index> <player> with <item> [count]
```

The 1.20.1 `from block`, `from entity-vanilla`, and `from entity-curios` branches are not present
in the current 1.21.1 command tree.

## Compatibility versioning

The Accessories, Trinkets, and Curios-family bridges are version-specific. Never install or copy
compat classes across Minecraft versions.
