# Items and inventory in 1.20.1

## Item hooks

`ICurioItem` is the main behavior interface. Implement only the hooks you need.

### Equip lifecycle

```java
public final class FocusItem implements ICurioItem {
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
        // Tick while equipped.
    }

    @Override
    public void onUnequip(
        SlotContext context,
        ItemStack newStack,
        ItemStack stack
    ) {
        // Undo state.
    }
}
```

Other common hooks:

| Method | Purpose |
|---|---|
| `canEquipFromUse` / `onEquipFromUse` | Right-click/use equip behavior |
| `getEquipSound` | Equip sound |
| `canSync` / `writeSyncData` / `readSyncData` | Extra client sync data |
| `getSlotsTooltip` / `getAttributesTooltip` | Tooltip lines |
| `getDropRule` | Drop/keep/destroy behavior |
| `makesPiglinsNeutral` | Gold-armor-like piglin behavior |
| `canWalkOnPowderedSnow` | Powder-snow walking |
| `isEnderMask` | Enderman mask |

`ICurio` is the resolved behavior attached to a particular stack and mirrors these hooks without
the extra `ItemStack` parameter.

## Access an entity inventory

```java
ICuriosItemHandler inventory =
    CuriosApi.getCuriosInventory(player).orElseThrow();

ICurioStacksHandler rings =
    inventory.getStacksHandler("ring").orElseThrow();

ItemStack firstRing =
    rings.getStacks().getStackInSlot(0);
```

Important methods:

| Method | Purpose |
|---|---|
| `getCurios()` | All slot handlers |
| `getEquippedCurios()` | Flat equipped item-handler view |
| `findFirstCurio(itemOrPredicate)` | First match |
| `findCurios(itemOrPredicate)` | All matches |
| `findCurio(slot, index)` | Exact slot |
| `setEquippedCurio(slot, index, stack)` | Replace one equipped stack |
| `isEquipped(itemOrPredicate)` | Presence check |

Mutate authoritative stacks on the server through the Curios API so hooks and synchronization run.

## Attribute modifiers

1.20.1 identifies modifiers with a UUID:

```java
UUID id = UUID.fromString(
    "2e782467-9e76-4ec0-bc50-2f1ab0dac9d4");

CuriosApi.addModifier(
    stack,
    Attributes.ARMOR,
    "focus_armor",
    id,
    2.0,
    AttributeModifier.Operation.ADDITION,
    "ring"
);
```

Add a slot-capacity modifier with:

```java
CuriosApi.addSlotModifier(
    stack,
    "ring",             // target slot capacity
    "extra_ring",       // modifier name
    id,
    1.0,
    AttributeModifier.Operation.ADDITION,
    "examplemod_focus"  // slot providing the effect
);
```

Use a stable UUID per effect. A new random UUID on every calculation causes stale modifiers.

## Dynamic slot modifiers

At runtime, prefer inventory-level modifiers:

```java
inventory.addTransientSlotModifier(
    "ring",
    id,
    "ritual_bonus",
    2.0,
    AttributeModifier.Operation.ADDITION
);
```

`addTransientSlotModifier` is not saved. `addPermanentSlotModifier` is saved with the inventory.
Do not resize a `IDynamicStackHandler` directly to fake capacity changes.

## Related guides

- [Add an item to a slot](Add-an-Item-to-a-Slot)
- [Dynamic slot modifiers](Dynamic-Slot-Modifiers)
