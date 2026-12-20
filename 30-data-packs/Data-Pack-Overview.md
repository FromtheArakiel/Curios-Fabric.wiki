# Data-pack overview

Native Curios Fabric data uses:

```text
data/<namespace>/curiosfabric/slots/<slot-id>.json
data/<namespace>/curiosfabric/entities/<file>.json
```

Slot definitions load before entity assignments. An entity file can reference only a slot that
exists by the time entities are resolved.

## Two files do different jobs

| File | Purpose |
|---|---|
| Slot JSON | Defines capacity, icon, ordering, validator, cosmetic, and drop behavior |
| Entity JSON | Assigns existing slot IDs to entity types |

Defining a slot does not automatically give it to players. Add an entity assignment for
`minecraft:player`.

## Native versus upstream paths

Core Curios Fabric reads only `curiosfabric/slots` and `curiosfabric/entities`.

```text
data/examplemod/curiosfabric/slots/examplemod_focus.json  # native
data/examplemod/curios/slots/charm.json                   # compat module only
```

The separate `curiosfabric-compat` mod registers upstream `curios/` directories for its
Forge/NeoForge Curios bridge.

## Quick start

1. [Define a slot](Slot-JSON-Reference).
2. [Assign it to players](Entity-JSON-Reference).
3. [Tag compatible items](Item-Tags-and-Validators).
4. Add an icon and language entry using [Localization and icons](Localization-and-Icons).
5. Use [Data-pack examples](Data-Pack-Examples) as a complete reference.

## Data generation

Java mods can generate the same files with:

- [1.20.1 CuriosDataProvider](API-1.20.1-Data-Generation)
- [1.21.1 CuriosDataProvider](API-1.21.1-Data-Generation)
