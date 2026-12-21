# Add an item to a slot

Prefer item tags. Use a custom validator only when eligibility depends on the stack itself, and
implement `ICurioItem` only when the item needs behavior.

## 1. Tag the item

For slot `ring`, create:

```text
1.20.1: data/curiosfabric/tags/items/ring.json
1.21.1: data/curiosfabric/tags/item/ring.json
26.1.2: data/curiosfabric/tags/item/ring.json
```

```json
{
  "replace": false,
  "values": [
    "examplemod:focus"
  ]
}
```

The tag namespace is always `curiosfabric`.

The default `curiosfabric:tag` validator checks:

- `curiosfabric:<slot-id>`;
- `curiosfabric:curio`, which matches every slot.

## 2. Allow several slots

Add the item to each valid slot tag:

```json
{
  "values": ["examplemod:focus"]
}
```

Repeat that content in both `ring.json` and `charm.json`.

## 3. Use a custom validator for stack data

1.20.1 and 1.21.1:

```java
ResourceLocation id =
    ResourceLocation.fromNamespaceAndPath("examplemod", "charged_focus");

CuriosApi.registerCurioPredicate(id, result ->
    result.stack().hasFoil());
```

26.1.2:

```java
Identifier id =
    Identifier.fromNamespaceAndPath("examplemod", "charged_focus");

CuriosSlotTypes.registerPredicate(
    id,
    (slotContext, stack) -> stack.hasFoil()
);
```

Reference it in slot JSON:

```json
{
  "validators": [
    "curiosfabric:tag",
    "examplemod:charged_focus"
  ]
}
```

Validators are ORed.

## 4. Add behavior

Implement `ICurioItem` on the item class:

```java
public final class FocusItem extends Item implements ICurioItem {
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

For an external item class, call:

```java
CuriosApi.registerCurio(MyItems.FOCUS, new ICurioItem() {});
```

## 5. Restrict right-click equip

Override:

```java
canEquipFromUse(SlotContext context, ItemStack stack)
```

Set `onEquipFromUse` for custom server-side equip behavior and `getEquipSound` for the sound.

## Equip target priority

If an item matches an ordinary slot and the generic `curio` slot, shift-click tries:

```text
ordinary merge -> ordinary empty
-> generic merge -> generic empty
```

Right-click equip also prefers ordinary compatible slots. This rule does not change slot display
order.
