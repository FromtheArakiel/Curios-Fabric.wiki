# API 1.20.1 overview

Use this guide when developing a Fabric mod against Curios Fabric on Minecraft 1.20.1.

The public API is under:

```text
dev.arakiel.curiosfabric.api
```

## Main entry points

| Task | Use |
|---|---|
| Query slots | `CuriosApi.getSlot`, `getSlots`, `getEntitySlots` |
| Query a stack | `CuriosApi.getItemStackSlots`, `getCurio`, `isStackValid` |
| Access an entity inventory | `CuriosApi.getCuriosInventory` |
| Add item behavior | Implement or register `ICurioItem` |
| Add an equip restriction | Item tag, custom validator, `canEquip`, or equip event |
| Render on a player | `CuriosRendererRegistry` |
| Generate slot/entity JSON | `CuriosDataProvider` |

## Register item behavior

Most items can implement `ICurioItem` directly:

```java
public final class FocusItem extends Item implements ICurioItem {
    @Override
    public void curioTick(SlotContext context, ItemStack stack) {
        // Run equipped behavior.
    }
}
```

Use explicit registration for an item class you do not own:

```java
CuriosApi.registerCurio(MyItems.FOCUS, new ICurioItem() {
    @Override
    public boolean canEquip(SlotContext context, ItemStack stack) {
        return context.entity() instanceof Player;
    }
});
```

## Query slots and inventories

```java
boolean valid = CuriosApi.isStackValid(
    new SlotContext("ring", player, 0, false, true),
    stack
);

CuriosApi.getCuriosInventory(player).ifPresent(inventory -> {
    inventory.findFirstCurio(MyItems.FOCUS).ifPresent(result -> {
        String slot = result.slotContext().identifier();
        int index = result.slotContext().index();
    });
});
```

`getSlot` and `getEntitySlots` describe available slot types. `getCuriosInventory` returns the
live stacks for one entity.

## Add a custom validator

Register a predicate, then reference its ID in slot JSON:

```java
ResourceLocation id =
    ResourceLocation.fromNamespaceAndPath("examplemod", "charged_focus");

CuriosApi.registerCurioPredicate(id, result ->
    result.stack().hasFoil());
```

```json
{
  "validators": [
    "curiosfabric:tag",
    "examplemod:charged_focus"
  ]
}
```

Validators are ORed. For ordinary item membership, prefer a
`curiosfabric:<slot>` item tag over a custom predicate.

## Next steps

- [Items and inventory](API-1.20.1-Items-and-Inventory)
- [Events and rendering](API-1.20.1-Events-and-Rendering)
- [Data generation](API-1.20.1-Data-Generation)
- [Create a custom slot](Create-a-Custom-Slot)
