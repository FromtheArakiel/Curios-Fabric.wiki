# Version matrix

## Supported versions

| Property | 1.20.1 | 1.21.1 | 26.1.2 |
|---|---|---|---|
| Minecraft | 1.20.1 | 1.21.1 | 26.1.2 |
| Java | 21 | 21 | 25 |
| Curios Fabric version line | `5.x+1.20.1` | `9.x+1.21.1` | `15.0.2+26.1.2` |
| Gemini | 1.x | 1.x | `>=2.0.0` |
| Core project | `1.20.1/` | `1.21.1/` | `26.1.2/` |
| Compat project | `compat1.20.1/` | `compat1.21.1/` | `compat26.1.2/` |
| Native data namespace | `curiosfabric` | `curiosfabric` | `curiosfabric` |
| Native slot path | `data/<namespace>/curiosfabric/slots/` | same | same |
| Native entity path | `data/<namespace>/curiosfabric/entities/` | same | same |
| Native item-tag path | `data/curiosfabric/tags/items/` | `data/curiosfabric/tags/item/` | `data/curiosfabric/tags/item/` |
| Resource location type | `ResourceLocation` | `ResourceLocation` | `Identifier` |
| Attribute identity | UUID | `ResourceLocation` | `Identifier` |
| Schema data | Stack NBT | Item Data Components | `curiosfabric:attribute_modifiers` component |
| Dynamic equip event | `CurioEquipEvent` / `CurioUnequipEvent` | `CurioCanEquipEvent` / `CurioCanUnequipEvent` | `CurioCanEquipEvent` / `CurioCanUnequipEvent` |
| Public event bus | Facade in `common.event` | `api.event.CuriosEventBus` | Gemini-backed `api.event.CuriosEventBus` |
| Capability identity | Static Fabric helpers | Static Fabric helpers | Real Gemini capabilities under `curiosfabric:*` |
| Item-handler interfaces | `common.inventory` | `api.type.inventory` | `api.type.inventory` |
| Slot entrypoint location | Not part of API tree | `CuriosEntrypoint` | `common.extension.CuriosEntrypoint` |
| Slot registration | JSON/config/compat paths | JSON or `CuriosEntrypoint` | JSON or `CuriosDataProvider` |
| Slot extensions | API types not exposed | `api.extensions` | `api.extensions` with Fabric lifecycle registration |

> [!WARNING]
> Do not mix API examples across Minecraft versions. Package names can match while signatures,
> modifier storage, tag paths, and handler interfaces differ.

## Compatibility modules

| Minecraft | Compatibility sources |
|---|---|
| 1.20.1 | Forge Curios, Accessories, Trinkets |
| 1.21.1 | NeoForge Curios, Accessories, Trinkets |
| 26.1.2 | Trinkets 4 |

Compatibility bridges are separate mods. The set of bridges is version-specific, and none of them
changes the native data-pack format. Use [Compatibility architecture](Compatibility-Architecture)
for mapping and namespace behavior.

## Choosing a data format

- New native Curios Fabric content uses `curiosfabric/slots` and `curiosfabric/entities` on all
  maintained versions.
- Generated native content uses `CuriosDataProvider`, which writes under `curiosfabric/`.
- Upstream `curios/slots` and `curios/entities` are compatibility inputs only when the
  Forge/NeoForge Curios bridge is present; they are not native core data.
