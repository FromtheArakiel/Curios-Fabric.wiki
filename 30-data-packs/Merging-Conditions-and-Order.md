# Merging, conditions, and order

Multiple files can define the same slot ID. Curios merges their fields into one slot definition.

## Important merge rules

Without `replace`:

- `order` keeps the lower value;
- `size` with `SET` keeps the larger value;
- `ADD` and `REMOVE` update the size adjustment;
- `use_native_gui` and `render_toggle` combine with AND;
- `add_cosmetic` combines with OR;
- provided `icon` and `drop_rule` overwrite;
- validators append.

With `replace: true`, `order`, `size`, and the boolean fields take this file's value. Omitted fields
are still not reset, and validators are still not cleared.

Use prefix-based slot IDs so unrelated mods do not merge accidentally:

```text
examplemod_focus
othermod_focus
```

## Display order

Sorting is separate from equip-target selection.

Curios Fabric:

1. places native slots before compatibility-source slots;
2. sorts explicit `order` values;
3. on 1.21.1 and 26.1.2 places slots with no explicit order after explicitly ordered slots;
4. breaks ties by identifier.

To make placement stable across versions, set `order` explicitly.

## Resource conditions

Skip a file unless another mod is loaded:

```json
{
  "fabric:load_conditions": [
    {
      "condition": "fabric:all_mods_loaded",
      "values": ["examplecompat"]
    }
  ]
}
```

Conditions are evaluated before the file is applied.

## Reloading

On reload:

1. slot files rebuild the slot table;
2. entity files rebuild assignments against that slot table;
3. existing inventories reconcile size changes;
4. clients receive the new definitions and state.

Avoid conditions that randomly change between client and server; both sides must agree on the slot
table.
