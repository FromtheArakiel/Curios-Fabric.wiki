# Events and rendering in 26.1.2

## Events

The public event facade is:

```java
dev.arakiel.curiosfabric.api.event.CuriosEventBus
```

It dispatches through Gemini's event bus while keeping Curios event types:

```java
Subscription subscription = CuriosEventBus.register(
    CurioCanEquipEvent.class,
    event -> {
        if (event.getStack().is(MyItems.SEALED_RING)) {
            event.setEquipResult(TriState.FALSE);
        }
    }
);
```

`register` returns a Gemini `Subscription`. Keep it if the listener should be removed later, then
call `subscription.close()` or `CuriosEventBus.unregister(subscription)`.

Equip and unequip results use Minecraft's `net.minecraft.util.TriState`:

```text
TRUE / DEFAULT / FALSE
```

Common events:

| Event | Use |
|---|---|
| `CurioCanEquipEvent` / `CurioCanUnequipEvent` | Allow, deny, or defer an operation |
| `CurioChangeEvent.Item` | React to an item stack change |
| `CurioChangeEvent.State` | React to a slot state change |
| `CurioAttributeModifierEvent` | Add, replace, or remove effective modifiers |
| `DropRulesEvent` / `CurioDropsEvent` | Change death-drop handling |
| `SlotModifiersUpdatedEvent` | React to slot-capacity changes |

## Slot extensions

The public extension types remain in `api.extensions`: `ICurioSlotExtension` and
`RegisterCuriosExtensionsEvent`. On Fabric, register extension implementations during the
`curiosfabric` lifecycle entrypoint so they are available before Curios builds its runtime slot
registry.

Modifier events build a `CurioAttributeModifiers` result:

```java
CuriosEventBus.register(CurioAttributeModifierEvent.class, event -> {
    if (event.getItemStack().is(MyItems.FOCUS)) {
        event.addModifier(
            Attributes.MAX_HEALTH,
            new AttributeModifier(
                Identifier.fromNamespaceAndPath(
                    "examplemod", "focus_health"),
                2.0D,
                AttributeModifier.Operation.ADD_VALUE
            ),
            "ring"
        );
    }
});
```

## Advancement trigger

`CuriosTriggers.equip()` builds criteria for the `curiosfabric:equip_curio` trigger:

```java
Criterion<? extends CriterionTriggerInstance> criterion =
    CuriosTriggers.equip()
        .withItem(ItemPredicate.Builder.item().of(MyItems.FOCUS))
        .withSlot(SlotPredicate.Builder.slot().of("ring"))
        .build();
```

The slot condition is serialized under `curiosfabric:slot`:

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

`index` is optional. The old `curios:slot` field is not recognized.

## Render a worn item

Register a renderer during client initialization:

```java
CuriosRendererRegistry.register(
    MyItems.FOCUS,
    FocusRenderer::new
);
```

26.1.2 rendering is state-based. `ICurioRenderer` receives the current stack, `SlotContext`, pose,
`SubmitNodeCollector`, light, render state, render-layer parent, renderer context, partial tick,
and animation age.

For source compatibility with older NeoForge Curios renderers, the deprecated `MultiBufferSource`
overload is still present. The new `SubmitNodeCollector` overload delegates to it by default, so
old implementations continue to run while new renderers should use the collector overload or
`ModelRender` / `HumanoidRender`.

For model-based curio rendering, implement `ICurioRenderer.HumanoidRender` or `ModelRender`:

```java
public final class FocusRenderer
    implements ICurioRenderer.HumanoidRender {

    @Override
    public EntityModel<HumanoidRenderState> getModel(
        ItemStack stack,
        SlotContext context
    ) {
        return FocusModel.INSTANCE;
    }

    @Override
    public Identifier getModelTexture(
        ItemStack stack,
        SlotContext context
    ) {
        return Identifier.fromNamespaceAndPath(
            "examplemod", "textures/entity/focus.png");
    }
}
```

`ModelRender` supplies model submission and foil handling through `SubmitNodeCollector`.
`HumanoidRender` also applies humanoid animation state and handles first-person rendering.

Preserve the incoming pose:

```java
poseStack.pushPose();
try {
    // Apply transforms or submit the model.
} finally {
    poseStack.popPose();
}
```

Respect `SlotContext.visible()` and never mutate gameplay stacks while rendering.

## Related guide

- [Render a curio on the player](Render-a-Curio-on-the-Player)
