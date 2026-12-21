# Events and rendering in 1.20.1

## Events

The 1.20.1 event facade is:

```java
dev.arakiel.curiosfabric.common.event.CuriosEventBus
```

Register by event class:

```java
CuriosEventBus.register(CurioEquipEvent.class, event -> {
    if (event.getStack().is(MyItems.SEALED_RING)) {
        event.setResult(EventResult.DENY);
    }
});
```

Common event types:

| Event | Use |
|---|---|
| `CurioEquipEvent` / `CurioUnequipEvent` | Allow or deny an operation |
| `CurioChangeEvent` | React to a slot replacement |
| `CurioAttributeModifierEvent` | Add/remove computed modifiers |
| `DropRulesEvent` | Override death-drop rules |
| `CurioDropsEvent` | Inspect collected drops or cancel handling |
| `SlotModifiersUpdatedEvent` | Refresh UI after capacity changes |

Equip and unequip use `EventResult`:

```text
DENY / DEFAULT / ALLOW
```

`DEFAULT` lets normal validators and item hooks decide.

For modifier events, mutate only through the event methods:

```java
CuriosEventBus.register(CurioAttributeModifierEvent.class, event -> {
    if (event.getItemStack().is(MyItems.FOCUS)) {
        event.addModifier(
            Attributes.MAX_HEALTH,
            new AttributeModifier(
                UUID.fromString(
                    "de7af995-5b5e-461f-b4a9-2e7c419e9c32"),
                "focus_health",
                2.0,
                AttributeModifier.Operation.ADDITION
            )
        );
    }
});
```

## Render a worn item

Implement `ICurioRenderer` and register it from client initialization:

```java
CuriosRendererRegistry.register(
    MyItems.FOCUS,
    FocusRenderer::new
);
```

The render method receives the stack, `SlotContext`, pose stack, entity model, buffer source,
light, and animation values. Preserve the incoming pose:

```java
poseStack.pushPose();
try {
    // Apply model-relative transforms and render.
} finally {
    poseStack.popPose();
}
```

`ICurioRenderer` provides helpers for sneak transforms and following humanoid head/body motion.
Respect `SlotContext.visible()`, and never mutate the equipped stack while rendering.

The slot icon shown in the GUI is separate from player rendering.

## Tooltip and equip-trigger helpers

`CuriosTooltip` creates slot-grouped tooltip sections:

```java
List<Component> lines = new CuriosTooltip()
    .forSlots("ring", "charm")
    .appendAdditive(
        Component.translatable("item.examplemod.focus.bonus"))
    .build();
```

`CuriosTriggers.equip()` builds a real `EquipCurioTrigger.Instance` for the
`curiosfabric:equip_curio` trigger:

```java
CriterionTriggerInstance criterion =
    CuriosTriggers.equip()
        .withItem(ItemPredicate.Builder.item().of(MyItems.FOCUS))
        .withSlot(SlotPredicate.Builder.slot().of("ring"))
        .build();
```

Omitted item or location filters are represented by their `ANY` predicates. The slot condition is
serialized under the `curiosfabric:slot` JSON field:

```json
{
  "criteria": {
    "first_ring": {
      "trigger": "curiosfabric:equip_curio",
      "conditions": {
        "curiosfabric:slot": {
          "slots": ["ring"],
          "index": { "min": 0, "max": 0 }
        }
      }
    }
  }
}
```

`slots` matches slot identifiers. `index` is optional; omitting it accepts every index of the listed
slot types. The pre-rename `curios:slot` field is not read.

## Related guide

- [Render a curio on the player](Render-a-Curio-on-the-Player)
