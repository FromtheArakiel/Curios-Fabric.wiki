# Items and inventory in 1.21.1

## Item behavior

`ICurioItem` receives the active stack and `SlotContext`:

```java
public final class FocusItem implements ICurioItem {
    @Override
    public boolean canEquip(
        SlotContext context,
        ItemStack stack
    ) {
        return context.entity() != null;
    }

    @Override
    public void curioTick(
        SlotContext context,
        ItemStack stack
    ) {
        // Run while equipped.
    }
}
```

Common methods:

| Method | Purpose |
|---|---|
| `hasCurioCapability` | Let a particular stack opt out |
| `getMaxStackSize` | Equipped stack limit |
| `canEquip` / `canUnequip` | Item-level permission |
| `canEquipFromUse` / `onEquipFromUse` | Right-click/use equip |
| `onEquip` / `onUnequip` / `curioTick` | Lifecycle |
| `getAttributeModifiers` | Programmatic modifiers |
| `canSync` / `writeSyncData` / `readSyncData` | Visual/state sync |
| `getDropRule` | Drop/keep/destroy behavior |

`ICurio` is the resolved behavior for one stack and mirrors the hooks without the extra stack
parameter.

## Access an entity inventory

```java
ICuriosItemHandler inventory =
    CuriosApi.getCuriosInventory(player).orElseThrow();

ICurioStacksHandler rings =
    inventory.getStacksHandler("ring").orElseThrow();

ItemStack firstRing =
    rings.getStacks().getStackInSlot(0);
```

Frequently used inventory calls:

| Method | Purpose |
|---|---|
| `getCurios()` | All slot handlers |
| `getEquippedCurios()` | Flat equipped `IItemHandlerModifiable` view |
| `findFirstCurio(itemOrPredicate)` | First match |
| `findCurios(itemOrPredicate)` | All matches |
| `findCurio(slot, index)` | Exact slot |
| `setEquippedCurio(slot, index, stack)` | Replace one equipped stack |
| `isEquipped(itemOrPredicate)` | Presence check |

Mutations must happen server-side through Curios so hooks, events, and synchronization run.

## Attribute modifiers

1.21.1 uses a resource location as modifier identity:

```java
ResourceLocation id =
    ResourceLocation.fromNamespaceAndPath(
        "examplemod", "focus_armor");

CuriosApi.addModifier(
    stack,
    Attributes.ARMOR,
    id,
    2.0,
    AttributeModifier.Operation.ADD_VALUE,
    "ring"
);
```

Add slot capacity with:

```java
CuriosApi.addSlotModifier(
    stack,
    "ring",              // target slot capacity
    id,
    1.0,
    AttributeModifier.Operation.ADD_VALUE,
    "examplemod_focus"   // slot providing the effect
);
```

Modifiers use the Minecraft 1.21 operations:

```text
ADD_VALUE / ADD_MULTIPLIED_BASE / ADD_MULTIPLIED_TOTAL
```

## Runtime slot modifiers

```java
inventory.addTransientSlotModifier(
    "ring",
    id,
    2.0,
    AttributeModifier.Operation.ADD_VALUE
);
```

Transient modifiers are lost on deserialization. Permanent modifiers serialize with the
inventory. Do not resize `IDynamicStackHandler` directly as a replacement.

## Related guides

- [Add an item to a slot](Add-an-Item-to-a-Slot)
- [Dynamic slot modifiers](Dynamic-Slot-Modifiers)
