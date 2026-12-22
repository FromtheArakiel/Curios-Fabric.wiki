# Data-pack version differences

Native slot and entity paths are the same on all maintained versions:

```text
data/<namespace>/curiosfabric/slots
data/<namespace>/curiosfabric/entities
```

## Main differences

| Area | 1.20.1 | 1.21.1 | 26.1.2 |
|---|---|---|---|
| Item-tag directory | `tags/items` | `tags/item` | `tags/item` |
| Missing `order` | Stored with default `1000` | Preserved as absent | Preserved internally; set explicitly for stable ordering |
| Loot modifier ID | UUID | `ResourceLocation` | `Identifier` |
| Loot operations | `addition`, `multiply_base`, `multiply_total` | `add_value`, `add_multiplied_base`, `add_multiplied_total` | same as 1.21.1 |
| Loot `replace` | Not present | Replaces existing modifiers when `true` | Replaces existing modifiers when `true` (JSON default `true`) |
| Loot function class | `common.util.SetCurioAttributesFunction` | same package | `api.common.loot.SetCurioAttributesFunction` |
| Loot slot-capacity attribute | `curios:<slot>` | `curios:<slot>` | `curiosfabric:<slot>` |
| Slot registration from code | JSON/config/compat paths | JSON or `CuriosEntrypoint` | JSON or `CuriosDataProvider` |
| Slot presentation extensions | Not exposed | `ICurioSlotExtension` | `ICurioSlotExtension` in `api.extensions`; Fabric registration lifecycle differs |

## Slot order

Set `order` explicitly when stable placement matters across versions. On 1.21.1 and 26.1.2,
absent order is kept separately from explicit values when sorting.

## Loot function migration

When moving from 1.20.1 to 1.21.1:

1. remove `name`;
2. replace the UUID `id` with a resource location;
3. rename operations to the 1.21 names;
4. update entity attribute IDs;
5. decide whether `replace` should clear existing Curios modifiers.

When moving from 1.21.1 to 26.1.2:

1. replace `ResourceLocation` with `Identifier`;
2. keep modifiers in `curiosfabric:attribute_modifiers`;
3. use `curiosfabric:<slot>` for slot-capacity loot modifiers;
4. move custom slot-capacity suppliers to `api.common.loot` and
   `api.common.slot.SlotTypePredicate`;
5. keep all native resource and capability names under `curiosfabric`.

See [Loot functions](Loot-Functions) for each schema.

## What stays the same

- slot and entity filenames;
- slot `size`, `operation`, GUI, cosmetic, render-toggle, icon, drop-rule, and validator names;
- entity `replace`, `entities`, and `slots` fields;
- validator OR semantics;
- entity files loading after slot files;
- native data using `curiosfabric/` and not `curios/`.
