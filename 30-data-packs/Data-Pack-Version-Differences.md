# Data-pack version differences

Native slot and entity paths are the same in both versions:

```text
data/<namespace>/curiosfabric/slots
data/<namespace>/curiosfabric/entities
```

## Main differences

| Area | 1.20.1 | 1.21.1 |
|---|---|---|
| Item-tag directory | `tags/items` | `tags/item` |
| Missing `order` | Stored with default `1000` | Preserved as absent |
| Loot modifier ID | UUID | Resource location |
| Loot operations | `addition`, `multiply_base`, `multiply_total` | `add_value`, `add_multiplied_base`, `add_multiplied_total` |
| Loot `replace` | Not present | Replaces existing Curios modifiers when `true` |
| Slot registration from code | JSON/config/compat paths | JSON or `CuriosEntrypoint` |
| Slot presentation extensions | Not exposed | `ICurioSlotExtension` |

## Slot order

Set `order` explicitly when stable placement matters across versions. On 1.21.1, absent order is
kept as absent and sorts after explicit values within the same source tier.

## Loot function migration

When moving from 1.20.1 to 1.21.1:

1. remove `name`;
2. replace the UUID `id` with a resource location;
3. rename operations to the 1.21 names;
4. update entity attribute IDs;
5. decide whether `replace` should clear existing Curios modifiers.

See [Loot functions](Loot-Functions) for both schemas.

## What stays the same

- slot and entity filenames;
- slot `size`, `operation`, GUI, cosmetic, render-toggle, icon, drop-rule, and validator names;
- entity `replace`, `entities`, and `slots` fields;
- validator OR semantics;
- entity files loading after slot files;
- native data using `curiosfabric/` and not `curios/`.
