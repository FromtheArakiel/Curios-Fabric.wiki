# Troubleshooting

Start by checking the exact symptom, then inspect the latest log.

## Slot does not appear

Check:

1. Is the file under `data/<namespace>/curiosfabric/slots/`?
2. Is the filename the expected slot ID?
3. Does the JSON parse?
4. Do `fabric:load_conditions` pass?
5. Does `/curiosfabric list` show it?

An upstream path under `curios/slots/` is ignored unless the version's compat build includes the
Forge/NeoForge Curios bridge. That applies to 1.20.1 and 1.21.1, not the Trinkets-only 26.1.2
compat build.

## Player does not receive the slot

Check the entity file:

```text
data/<namespace>/curiosfabric/entities/<file>.json
```

- `entities` includes `minecraft:player`.
- `slots` contains the exact runtime ID.
- `replace: true` is not clearing other definitions.
- The file's conditions pass.

On 1.20.1 and 1.21.1, avoid `#entity_tag` references because the current parser passes the leading
`#` to resource-location parsing. Use direct entity IDs there. This is fixed in 26.1.2.

## Item will not equip

Check in this order:

1. the slot has `curiosfabric:tag` or the intended custom validator;
2. the item is in `curiosfabric:<slot>` or `curiosfabric:curio`;
3. the tag uses `tags/items` on 1.20.1 and `tags/item` on 1.21.1/26.1.2;
4. the custom validator passes;
5. `ICurioItem.canEquip` passes;
6. no equip event denies it.

If the item is from Accessories, Trinkets, or upstream Curios, check the matching version-specific
compat bridge. In 26.1.2, only Trinkets is bridged.

## Item goes into the wrong slot

Curios does not reorder the GUI to change equip targets. For shift-click it tries:

```text
ordinary merge -> ordinary empty
-> generic curio merge -> generic empty
```

Check whether the item is tagged for both the specific slot and the universal `curiosfabric:curio`
slot.

## Slot name is a raw key

For native slot `examplemod_focus`, provide:

```json
{
  "curiosfabric.identifier.examplemod_focus": "Focus"
}
```

Check the mapping ID, language file path, locale, and comma/quote syntax.

## Slot icon is missing

For:

```json
{
  "icon": "examplemod:slot/focus"
}
```

the file must be:

```text
assets/examplemod/textures/slot/focus.png
```

## Worn item is not rendered

Check:

- renderer registered during client initialization;
- renderer resolves for the item and installed upstream version;
- stack exists in functional or cosmetic storage;
- render state is enabled;
- `SlotContext.visible()` is respected;
- renderer restores the pose stack.

A slot icon does not prove that a worn renderer is registered.

## Inventory changes do not persist

Client handlers are synchronized views. Make authoritative changes on the server through:

- `setEquippedCurio`;
- `setStackInSlot`;
- Curios inventory/menu operations;
- slot modifier methods.

## Compatibility crash or missing helper

Check:

- core, compat, and upstream mod match the Minecraft version;
- only the matching compat jar is installed;
- the upstream mod version is supported;
- the latest log contains no mixin or transformer failure.

If the issue disappears without `curiosfabric-compat`, it is a bridge issue rather than a native
slot/inventory issue.

## Advancement trigger does not fire

Check that the trigger ID is `curiosfabric:equip_curio` and that the slot predicate is stored under
`curiosfabric:slot`:

```json
{
  "trigger": "curiosfabric:equip_curio",
  "conditions": {
    "curiosfabric:slot": {
      "slots": ["ring"]
    }
  }
}
```

The pre-rename `curios:slot` field is no longer recognized on 1.20.1, 1.21.1, or 26.1.2.

## Reporting an issue

Include:

- Minecraft, Fabric Loader, Fabric API, Curios Fabric, and Compat versions;
- mod list;
- reproduction steps;
- `/curiosfabric list` output;
- relevant slot/entity JSON;
- latest log or crash report.
