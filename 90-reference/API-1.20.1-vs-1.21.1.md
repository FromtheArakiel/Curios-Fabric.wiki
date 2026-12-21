# API 1.20.1 vs 1.21.1

The two versions use the same top-level package, but their signatures and some support packages
differ. Do not copy imports or compiled code between them.

## Migration table

| Area | 1.20.1 | 1.21.1 |
|---|---|---|
| Attribute identity | UUID | `ResourceLocation` |
| Attribute operations | `ADDITION`, `MULTIPLY_BASE`, `MULTIPLY_TOTAL` | `ADD_VALUE`, `ADD_MULTIPLIED_BASE`, `ADD_MULTIPLIED_TOTAL` |
| Attribute storage | Stack NBT | `CurioAttributeModifiers` component |
| Equip event | `CurioEquipEvent` / `CurioUnequipEvent` | `CurioCanEquipEvent` / `CurioCanUnequipEvent` |
| Equip result | `EventResult` | `TriState` |
| Event bus | `common.event.CuriosEventBus` | `api.event.CuriosEventBus` |
| Base item handlers | `common.inventory` | `api.type.inventory` |
| Slot order getter | `int getOrder()` | `OptionalInt getOrder()` |
| Slot source/mapping getters | Not on public `ISlotType` | `getSource()` / `getMappingIdentifier()` |
| Slot entrypoint | Not exposed | `CuriosEntrypoint` |
| Slot extensions | Not exposed | `api.extensions` |
| Item tags | `tags/items/` | `tags/item/` |

## Item query example

The high-level API is mostly shared:

```java
CuriosApi.getCuriosInventory(player).ifPresent(inventory ->
    inventory.findFirstCurio(MyItems.FOCUS)
);
```

## Equip event example

1.20.1:

```java
CuriosEventBus.register(CurioEquipEvent.class, event ->
    event.setResult(EventResult.DENY)
);
```

1.21.1:

```java
CuriosEventBus.register(CurioCanEquipEvent.class, event ->
    event.setEquipResult(TriState.FALSE)
);
```

## Attribute example

1.20.1:

```java
CuriosApi.addModifier(
    stack,
    Attributes.ARMOR,
    "focus_armor",
    UUID.fromString("2e782467-9e76-4ec0-bc50-2f1ab0dac9d4"),
    2.0,
    AttributeModifier.Operation.ADDITION,
    "ring"
);
```

1.21.1:

```java
CuriosApi.addModifier(
    stack,
    Attributes.ARMOR,
    ResourceLocation.fromNamespaceAndPath("examplemod", "focus_armor"),
    2.0,
    AttributeModifier.Operation.ADD_VALUE,
    "ring"
);
```

## Porting checklist

1. Choose the correct version source tree.
2. Move data from `curios/` to `curiosfabric/` for native content.
3. Move tags to `curiosfabric:*` and use the correct `tags/item(s)` folder.
4. Update attribute IDs and operation names.
5. Replace event names, result enums, and bus imports.
6. Update handler imports and any `OptionalInt` order logic.

See [Port from upstream Curios](Port-from-Upstream-Curios) for the full migration flow.

For the next version transition, see [API 1.21.1 vs 26.1.2](API-1.21.1-vs-26.1.2).
