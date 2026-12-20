# API 1.21.1 overview

Use this guide when developing a Fabric mod against Curios Fabric on Minecraft 1.21.1.

Most gameplay code starts with:

```java
dev.arakiel.curiosfabric.api.CuriosApi
```

## Quick map

| Task | Use |
|---|---|
| Query slots | `CuriosApi.getSlot`, `getSlots`, `getEntitySlots` |
| Query compatible slots for a stack | `CuriosApi.getItemStackSlots` |
| Access an entity inventory | `CuriosApi.getCuriosInventory` |
| Add item behavior | Implement or register `ICurioItem` |
| Register code-driven slot types | `CuriosEntrypoint` |
| Generate JSON | `CuriosDataProvider` |
| Render on a player | `CuriosRendererRegistry` |
| Customize slot display/tooltip | `ICurioSlotExtension` |

## Register an item

Implement `ICurioItem` directly:

```java
public final class FocusItem extends Item implements ICurioItem {
    @Override
    public void curioTick(SlotContext context, ItemStack stack) {
        // Run equipped behavior.
    }
}
```

For an item class you do not own:

```java
CuriosApi.registerCurio(MyItems.FOCUS, new ICurioItem() {
    @Override
    public boolean canEquip(SlotContext context, ItemStack stack) {
        return context.entity() != null;
    }
});
```

## Query equipped items

```java
CuriosApi.getCuriosInventory(player).ifPresent(inventory -> {
    inventory.findFirstCurio(MyItems.FOCUS).ifPresent(result -> {
        SlotContext context = result.slotContext();
        String slot = context.identifier();
        int index = context.index();
    });
});
```

## Register slots from code

Declare a `curiosfabric` entrypoint:

```json
{
  "entrypoints": {
    "curiosfabric": [
      "com.example.examplemod.ExampleCuriosEntrypoint"
    ]
  }
}
```

Implement the entrypoint:

```java
public final class ExampleCuriosEntrypoint
    implements CuriosEntrypoint {

    @Override
    public void createSlots(
        Consumer<SlotTypeMessage> registrar
    ) {
        registrar.accept(
            new SlotTypeMessage.Builder("examplemod_focus")
                .size(1)
                .priority(250)
                .icon(ResourceLocation.fromNamespaceAndPath(
                    "examplemod", "slot/focus"))
                .build()
        );
    }
}
```

Data-pack JSON is preferred for ordinary slot registration. Use
`registerExtensions` from the same entrypoint to add slot presentation behavior.

## Next steps

- [Items and inventory](API-1.21.1-Items-and-Inventory)
- [Events and rendering](API-1.21.1-Events-and-Rendering)
- [Data generation](API-1.21.1-Data-Generation)
- [Create a custom slot](Create-a-Custom-Slot)
