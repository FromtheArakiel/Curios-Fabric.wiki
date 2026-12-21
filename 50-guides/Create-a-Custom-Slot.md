# Create a custom slot

This guide creates a slot named `examplemod_focus`.

## 1. Define the slot

Create:

```text
data/examplemod/curiosfabric/slots/examplemod_focus.json
```

```json
{
  "order": 250,
  "size": 1,
  "use_native_gui": true,
  "add_cosmetic": true,
  "render_toggle": true,
  "icon": "examplemod:slot/focus",
  "drop_rule": "ALWAYS_KEEP",
  "validators": [
    "curiosfabric:tag"
  ]
}
```

The filename is the slot ID. Always prefix it with your mod ID.

## 2. Assign it to players

Create:

```text
data/examplemod/curiosfabric/entities/examplemod_player.json
```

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

Leave `replace` at its default `false` so standard player slots remain.

## 3. Add an icon

Create:

```text
assets/examplemod/textures/slot/focus.png
```

The icon JSON references it as:

```json
{
  "icon": "examplemod:slot/focus"
}
```

## 4. Add the slot name

Create:

```text
assets/examplemod/lang/en_us.json
```

```json
{
  "curiosfabric.identifier.examplemod_focus": "Focus",
  "curiosfabric.modifiers.examplemod_focus": "Focus Slot"
}
```

## 5. Allow an item

Tag `examplemod:focus`:

```text
1.20.1: data/curiosfabric/tags/items/examplemod_focus.json
1.21.1: data/curiosfabric/tags/item/examplemod_focus.json
26.1.2: data/curiosfabric/tags/item/examplemod_focus.json
```

```json
{
  "replace": false,
  "values": [
    "examplemod:focus"
  ]
}
```

## 6. Verify

Reload resources and run:

```mcfunction
/curiosfabric list
```

Confirm that `examplemod_focus` appears with source `curiosfabric`.

## Check if something is missing

| Result | Check |
|---|---|
| Slot absent | Correct `curiosfabric/slots` path, valid JSON, passing conditions |
| Player cannot open it | Player entity assignment |
| Item will not enter | Item tag or custom validator |
| Raw translation key | Language path |
| Purple/black icon | Texture path and namespace |
| Slot collided with another mod | Prefixed JSON filename |

## Related pages

- [Slot JSON reference](Slot-JSON-Reference)
- [Entity JSON reference](Entity-JSON-Reference)
- [Add an item to a slot](Add-an-Item-to-a-Slot)
