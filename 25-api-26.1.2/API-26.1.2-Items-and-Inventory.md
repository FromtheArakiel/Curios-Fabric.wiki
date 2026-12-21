# Items and inventory in 26.1.2

## Item behavior

Implement `ICurioItem` on the item, or register a behavior for an item class you do not own.

```java
public final class FocusItem extends Item implements ICurioItem {
    @Override
    public boolean canEquip(SlotContext context, ItemStack stack) {
        return context.entity() != null;
    }

    @Override
    public void onEquip(
        SlotContext context,
        ItemStack previousStack,
        ItemStack stack
    ) {
        // Update server-side state.
    }

    @Override
    public void curioTick(SlotContext context, ItemStack stack) {
        // Run while equipped.
    }
}
```

For an external item:

```java
CuriosApi.registerCurio(MyItems.FOCUS, new ICurioItem() {
    @Override
    public boolean canEquip(SlotContext context, ItemStack stack) {
        return context.entity() != null;
    }
});
```

Common hooks include `canEquip`, `canUnequip`, `canEquipFromUse`, `onEquip`, `onUnequip`,
`curioTick`, `getDropRule`, synchronization hooks, tooltip hooks, and bonus-level hooks.

## Query an inventory

```java
ICuriosItemHandler inventory =
    CuriosApi.getCuriosInventory(player).orElseThrow();

ICurioStacksHandler rings =
    inventory.getStacksHandler("ring").orElseThrow();

ItemStack firstRing =
    rings.getStacks().getStackInSlot(0);
```

Useful calls:

| Method | Purpose |
|---|---|
| `getCurios()` | All slot handlers |
| `getEquippedCurios()` | Flat equipped `IItemHandlerModifiable` view |
| `findFirstCurio(...)` | First matching stack |
| `findCurios(...)` | All matching stacks |
| `findCurio(slot, index)` | Exact slot |
| `setEquippedCurio(slot, index, stack)` | Replace a functional stack |
| `isEquipped(...)` | Presence check |

Mutations must run on the server through Curios so hooks, events, validation, and synchronization
run normally.

## Gemini capabilities

```java
Optional<ICuriosItemHandler> inventory =
    CuriosCapability.getInventory(player);

Optional<IItemHandler> handler =
    CuriosCapability.getItemHandler(player);

Optional<ICurio> behavior =
    CuriosCapability.getItem(stack);
```

The capability IDs are:

```text
curiosfabric:inventory
curiosfabric:item_handler
curiosfabric:item
```

These calls use Gemini's capability registry and resolve providers backed by the same entity
component as `CuriosApi`. They are not separate copies of inventory state.

## Attribute modifiers

26.1.2 stores Curios modifiers in the item component registered as:

```text
curiosfabric:attribute_modifiers
```

Edit it through `CuriosDataComponents`:

```java
Identifier id =
    Identifier.fromNamespaceAndPath("examplemod", "focus_armor");

AttributeModifier modifier = new AttributeModifier(
    id,
    2.0D,
    AttributeModifier.Operation.ADD_VALUE
);

CuriosDataComponents.updateCurioAttributeModifiers(
    stack,
    Attributes.ARMOR,
    modifier,
    "ring"
);
```

Useful public APIs:

| API | Purpose |
|---|---|
| `CuriosDataComponents.getCurioAttributeModifiersOrEmpty` | Read stored modifiers |
| `CuriosDataComponents.updateCurioAttributeModifiers` | Replace, add, or remove entries |
| `CurioAttributeModifiers.builder()` | Build a modifier list |
| `CuriosApi.addModifier(...)` | Convenience mutation for a normal attribute |
| `CuriosApi.addSlotModifier(...)` | Add a slot-capacity modifier |

Operations are the Minecraft 26.1 operations:

```text
ADD_VALUE / ADD_MULTIPLIED_BASE / ADD_MULTIPLIED_TOTAL
```

When adding a slot-capacity modifier:

```java
CuriosApi.addSlotModifier(
    stack,
    "ring",
    id,
    1.0D,
    AttributeModifier.Operation.ADD_VALUE,
    "examplemod_focus"
);
```

The first slot name is the capacity being changed; the final string is the slot that must hold the
item for the modifier to apply.

`api.common.slot.SlotTypePredicate` can restrict an entry using slot ID, size, drop rule, cosmetic
support, and render-toggle support.

## Runtime slot modifiers

```java
inventory.addTransientSlotModifier(
    "ring",
    id,
    2.0D,
    AttributeModifier.Operation.ADD_VALUE
);
```

Transient modifiers disappear after deserialization. Permanent modifiers are serialized with the
entity inventory. Do not resize `IDynamicStackHandler` directly as a substitute for slot
modifiers.

## Related guides

- [Add an item to a slot](Add-an-Item-to-a-Slot)
- [Dynamic slot modifiers](Dynamic-Slot-Modifiers)
- [Data generation](API-26.1.2-Data-Generation)
