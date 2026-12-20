# Item tags and validators

The default slot validator, `curiosfabric:tag`, checks item tags.

## Native item-tag path

For slot `examplemod_focus`:

```text
1.20.1: data/curiosfabric/tags/items/examplemod_focus.json
1.21.1: data/curiosfabric/tags/item/examplemod_focus.json
```

Example:

```json
{
  "replace": false,
  "values": [
    "examplemod:focus"
  ]
}
```

The namespace is always `curiosfabric`, not the namespace of the slot file.

## Universal tag

`curiosfabric:curio` makes an item compatible with every slot using the default tag validator.

Use it sparingly; specific slot tags generally produce clearer equip behavior.

## Built-in validators

| Validator | Result |
|---|---|
| `curiosfabric:tag` | Check native slot/universal tags and available compat mappings |
| `curiosfabric:all` | Always accept |
| `curiosfabric:none` | Always reject |

Multiple validators are ORed:

```json
{
  "validators": [
    "curiosfabric:tag",
    "examplemod:charged_focus"
  ]
}
```

## Custom validator

Register a predicate when eligibility depends on stack data:

```java
ResourceLocation id =
    ResourceLocation.fromNamespaceAndPath("examplemod", "charged_focus");

CuriosApi.registerCurioPredicate(id, result ->
    result.stack().hasFoil());
```

Reference `examplemod:charged_focus` from slot JSON.

Use a custom validator for stack-data checks, and `ICurioItem.canEquip` for additional wearer or
context checks.

## Equip target priority

For shift-click, Curios tries:

```text
ordinary slot merge -> ordinary empty slot
-> generic curio merge -> generic empty slot
```

Use/right-click equip also prefers ordinary compatible slots over the generic `curio` slot. This
does not change UI display order.
