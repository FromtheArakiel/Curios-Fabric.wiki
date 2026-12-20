# Events and rendering in 1.21.1

## Events

The public event bus is:

```java
dev.arakiel.curiosfabric.api.event.CuriosEventBus
```

Register by event class:

```java
CuriosEventBus.register(CurioCanEquipEvent.class, event -> {
    if (event.getStack().is(MyItems.SEALED_RING)) {
        event.setEquipResult(TriState.FALSE);
    }
});
```

| Event | Use |
|---|---|
| `CurioCanEquipEvent` / `CurioCanUnequipEvent` | Allow, deny, or defer an operation |
| `CurioChangeEvent` | React to a slot change |
| `CurioAttributeModifierEvent` | Add/remove computed modifiers |
| `DropRulesEvent` / `CurioDropsEvent` | Change death drops |
| `SlotModifiersUpdatedEvent` | Refresh UI after capacity changes |

Equip results use `TriState`:

```text
TRUE / DEFAULT / FALSE
```

`DEFAULT` lets normal validators and item hooks decide.

## Slot extensions

`ICurioSlotExtension` customizes presentation:

| Method | Purpose |
|---|---|
| `getDisplayStack` | Override the stack drawn inside a slot |
| `getCloneStack` | Creative pick-item result |
| `getSlotTooltip` | Empty-slot tooltip |

Register from the Curios entrypoint:

```java
@Override
public void registerExtensions(
    RegisterCuriosExtensionsEvent event
) {
    event.registerSlotExtension(
        new FocusSlotExtension(),
        "examplemod_focus"
    );
}
```

One slot ID can have only one extension.

## Render on the player

Implement `ICurioRenderer` and register it during client initialization:

```java
CuriosRendererRegistry.register(
    MyItems.FOCUS,
    FocusRenderer::new
);
```

The renderer receives the stack, context, pose stack, entity model, buffers, light, and animation
values. Preserve the incoming pose:

```java
poseStack.pushPose();
try {
    // Apply model-relative transforms and render.
} finally {
    poseStack.popPose();
}
```

Respect `SlotContext.visible()`, and never mutate the equipped stack during rendering.

## Helpers

`CuriosTags` provides standard item-tag constants:

```java
stack.is(CuriosTags.RING)
```

`CuriosTooltip` builds slot-grouped tooltip sections:

```java
List<Component> lines = new CuriosTooltip()
    .forSlots(stack, player)
    .appendAdditive(
        Component.translatable("item.examplemod.focus.bonus"))
    .build();
```

## Related guide

- [Render a curio on the player](Render-a-Curio-on-the-Player)
