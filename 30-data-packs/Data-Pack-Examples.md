# Complete data-pack examples

This example defines one slot, gives it to players, tags an item, and adds its name.

## Slot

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

## Assign to players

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

`replace` is omitted, so the default `false` adds the slot without removing standard slots.

## Tag the item

1.20.1 path:

```text
data/curiosfabric/tags/items/examplemod_focus.json
```

1.21.1 path:

```text
data/curiosfabric/tags/item/examplemod_focus.json
```

26.1.2 uses the same `tags/item` path and `curiosfabric:*` tag namespace.

Content:

```json
{
  "replace": false,
  "values": [
    "examplemod:focus"
  ]
}
```

## Name and icon

Language:

```json
{
  "curiosfabric.identifier.examplemod_focus": "Focus",
  "curiosfabric.modifiers.examplemod_focus": "Focus Slot"
}
```

Texture:

```text
assets/examplemod/textures/slot/focus.png
```

## Verify

After reloading resources:

```mcfunction
/curiosfabric list
```

Check that `examplemod_focus` appears with source `curiosfabric`.

## Equip trigger

Place this content in an advancement file for your Minecraft version:

```text
1.20.1: data/examplemod/advancements/examplemod_equip_focus.json
1.21.1 and 26.1.2: data/examplemod/advancement/examplemod_equip_focus.json
```

```json
{
  "criteria": {
    "first_focus": {
      "trigger": "curiosfabric:equip_curio",
      "conditions": {
        "curiosfabric:slot": {
          "slots": ["examplemod_focus"],
          "index": { "min": 0, "max": 0 }
        }
      }
    }
  }
}
```

`index` is optional. The old `curios:slot` field is no longer recognized. All maintained versions
can produce the same criterion with `CuriosTriggers.equip()`.

See [Create a custom slot](Create-a-Custom-Slot) for a walkthrough of each file.
