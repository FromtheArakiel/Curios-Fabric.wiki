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

## Slot-capacity attributes

In both versions, a slot-capacity attribute is written as:

```json
{
  "attribute": "curios:ring"
}
```

The named slot must already exist on the server. Keep the `curios` namespace here even though
native slot files live under `curiosfabric/`.

## Migrating 1.20.1 to 1.21.1

1. Remove `name`.
2. Change `id` from a UUID to a resource location.
3. Rename `addition` to `add_value`.
4. Rename `multiply_base` to `add_multiplied_base`.
5. Rename `multiply_total` to `add_multiplied_total`.
6. Update entity attribute IDs to their 1.21.1 names.
7. Decide whether the generated item should replace existing Curios modifiers.

## Related pages

- [Items and inventory in 1.21.1](API-1.21.1-Items-and-Inventory)
- [Items and inventory in 1.20.1](API-1.20.1-Items-and-Inventory)
- [Data-pack version differences](Data-Pack-Version-Differences)
