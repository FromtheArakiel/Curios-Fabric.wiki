# Entity JSON reference

## Path

```text
data/<namespace>/curiosfabric/entities/<file>.json
```

The filename does not define a slot ID. Give each mod a prefixed file name.

## Example

```json
{
  "entities": [
    "minecraft:player"
  ],
  "slots": [
    "examplemod_focus"
  ]
}
```

## Fields

| Field | Default | Purpose |
|---|---|---|
| `replace` | `false` | Replace the entity's accumulated slot map instead of adding to it |
| `entities` | empty | Entity type IDs that receive the slots |
| `slots` | empty | Existing Curios slot IDs |
| `fabric:load_conditions` | none | Skip the file unless conditions match |

## Player assignment

Use:

```json
{
  "entities": ["minecraft:player"],
  "slots": ["examplemod_focus"]
}
```

Keep `replace` false to preserve the bundled player slots. Use `replace: true` only when the file
intentionally owns the entity's complete Curios slot list.

## Common mistakes

- Assigning a slot that has not been defined.
- Using the file name as the slot ID.
- Setting `replace: true` and accidentally removing other mods' slots.
- Referring to `curiosfabric:examplemod_focus`; entity JSON uses the runtime slot ID
  `examplemod_focus`.

Current builds should use direct entity IDs. The parser's `#entity_tag` branch has a known
leading-`#` issue documented in [Known limitations](Known-Limitations).
