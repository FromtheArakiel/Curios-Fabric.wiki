# Version matrix

## Supported versions

| Property | 1.20.1 | 1.21.1 |
|---|---|---|
| Minecraft | 1.20.1 | 1.21.1 |
| Core project | `1.20.1/` | `1.21.1/` |
| Native data namespace | `curiosfabric` | `curiosfabric` |
| Native slot path | `data/<namespace>/curiosfabric/slots/` | same |
| Native entity path | `data/<namespace>/curiosfabric/entities/` | same |
| Native item-tag path | `data/curiosfabric/tags/items/` | `data/curiosfabric/tags/item/` |
| Schema data | NBT-based attribute modifiers | Item Data Components |
| Dynamic equip event | `CurioEquipEvent` / `CurioUnequipEvent` | `CurioCanEquipEvent` / `CurioCanUnequipEvent` |
| Public event bus | Facade in `common.event` | `api.event.CuriosEventBus` |
| Item-handler interfaces | `common.inventory` | `api.type.inventory` |
| Public slot entrypoint | Not part of API tree | `CuriosEntrypoint` |
| Slot extensions | API types not exposed in current tree | `api.extensions` |

> [!WARNING]
> Do not mix an API example from one Minecraft version into the other. Package names can match while event signatures, modifier storage, tag paths, and handler interfaces differ.

## Compatibility modules

| Minecraft | Compatibility sources |
|---|---|
| 1.20.1 | Forge Curios, Accessories, Trinkets |
| 1.21.1 | NeoForge Curios, Accessories, Trinkets |

Compatibility bridges are separate mods. They do not change the native data-pack format. Use [Compatibility architecture](Compatibility-Architecture) for mapping and namespace behavior.

## Choosing a data format

- New native Curios Fabric content uses `curiosfabric/slots` and `curiosfabric/entities`.
- Generated native content uses `CuriosDataProvider`, which writes under `curiosfabric/`.
- Upstream `curios/slots` and `curios/entities` are compatibility inputs owned by a compatibility module, not native core data.
