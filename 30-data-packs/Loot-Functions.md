# Loot functions

Use:

```text
curiosfabric:set_curio_attributes
```

to add Curios attribute or slot-capacity modifiers to a generated item.

## 1.20.1 example

```json
{
  "function": "curiosfabric:set_curio_attributes",
  "modifiers": [
    {
      "name": "examplemod_focus_health",
      "attribute": "minecraft:generic.max_health",
      "operation": "addition",
      "amount": {
        "type": "minecraft:constant",
        "value": 4.0
      },
      "id": "7c5908dd-3e3f-4933-9c91-3c64775e77a1",
      "slot": "examplemod_focus"
    }
  ]
}
```

1.20.1 fields:

| Field | Meaning |
|---|---|
| `name` | Modifier name |
| `attribute` | Attribute ID, or `curios:<slot>` for capacity |
| `operation` | `addition`, `multiply_base`, or `multiply_total` |
| `amount` | Loot number provider |
| `id` | Optional stable UUID |
| `slot` | Slot ID or non-empty list of IDs |

## 1.21.1 example

```json
{
  "function": "curiosfabric:set_curio_attributes",
  "replace": true,
  "modifiers": [
    {
      "attribute": "minecraft:max_health",
      "operation": "add_value",
      "amount": {
        "type": "minecraft:constant",
        "value": 4.0
      },
      "id": "examplemod:focus_health",
      "slot": "examplemod_focus"
    }
  ]
}
```

1.21.1 fields:

| Field | Meaning |
|---|---|
| `replace` | `true` clears existing Curios modifiers first; `false` appends. Default: `true` |
| `attribute` | Attribute ID, or `curios:<slot>` |
| `operation` | `add_value`, `add_multiplied_base`, or `add_multiplied_total` |
| `amount` | Loot number provider |
| `id` | Required resource-location ID |
| `slot` | Slot ID or non-empty list of IDs |

`replace` applies only to the Curios attribute modifier component. It does not clear unrelated
stack components. When `slot` is a list, one slot is chosen using the loot context's random
source.

## 26.1.2 example

```json
{
  "function": "curiosfabric:set_curio_attributes",
  "replace": true,
  "modifiers": [
    {
      "id": "examplemod:focus_health",
      "attribute": "minecraft:max_health",
      "operation": "add_value",
      "amount": {
        "type": "minecraft:constant",
        "value": 4.0
      },
      "slot": ["examplemod_focus"]
    }
  ]
}
```

The 26.1.2 schema is defined by `api.common.loot.SetCurioAttributesFunction`:

| Field | Meaning |
|---|---|
| `replace` | `true` clears the existing `curiosfabric:attribute_modifiers` component first |
| `id` | Required `Identifier` modifier identity |
| `attribute` | Vanilla attribute ID or `curiosfabric:<slot>` for slot capacity |
| `operation` | `add_value`, `add_multiplied_base`, or `add_multiplied_total` |
| `amount` | Loot number provider |
| `slot` | List of slot selectors. A selector may be a slot ID or a metadata predicate object |

A 26.1.2 selector can match more than the slot ID:

```json
{
  "slot": [
    {
      "id": ["ring"],
      "size": { "min": 1, "max": 4 },
      "add_cosmetic": true,
      "render_toggle": true,
      "drop_rule": "always_keep"
    }
  ]
}
```

The fields are defined by `api.common.slot.SlotTypePredicate`. Omitted fields match any value.

## Slot-capacity attributes

For 1.20.1 and 1.21.1, a slot-capacity attribute is written as:

```json
{
  "attribute": "curios:ring"
}
```

For 26.1.2, use the project namespace:

```json
{
  "attribute": "curiosfabric:ring"
}
```

The named slot must already exist on the server.

## Migrating 1.20.1 to 1.21.1

1. Remove `name`.
2. Change `id` from a UUID to a resource location.
3. Rename `addition` to `add_value`.
4. Rename `multiply_base` to `add_multiplied_base`.
5. Rename `multiply_total` to `add_multiplied_total`.
6. Update entity attribute IDs to their 1.21.1 names.
7. Decide whether the generated item should replace existing Curios modifiers.

## Migrating 1.21.1 to 26.1.2

1. Replace `ResourceLocation` with `Identifier` in generated code.
2. Change slot-capacity attributes from `curios:<slot>` to `curiosfabric:<slot>`.
3. Change every modifier `slot` field to a JSON list, for example `"slot": ["ring"]`.
4. Use predicate objects when matching slot metadata such as size, cosmetics, rendering, or drop
   rule.
5. Import `SetCurioAttributesFunction` from `api.common.loot`.

## Related pages

- [Items and inventory in 1.21.1](API-1.21.1-Items-and-Inventory)
- [Items and inventory in 1.20.1](API-1.20.1-Items-and-Inventory)
- [Items and inventory in 26.1.2](API-26.1.2-Items-and-Inventory)
- [Data-pack version differences](Data-Pack-Version-Differences)
