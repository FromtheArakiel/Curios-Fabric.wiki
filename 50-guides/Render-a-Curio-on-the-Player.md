# Render a curio on the player

## 1. Implement the renderer

Implement `ICurioRenderer`:

```java
@Override
public <T extends LivingEntity, M extends EntityModel<T>> void render(
    ItemStack stack,
    SlotContext context,
    PoseStack poseStack,
    RenderLayerParent<T, M> parent,
    MultiBufferSource buffers,
    int light,
    float limbSwing,
    float limbSwingAmount,
    float partialTicks,
    float ageInTicks,
    float netHeadYaw,
    float headPitch
) {
    if (!context.visible()) {
        return;
    }

    poseStack.pushPose();
    try {
        // Transform relative to the entity model, then render.
    } finally {
        poseStack.popPose();
    }
}
```

Use the supplied model and animation values. Do not look up a different entity and assume it is
being rendered.

## 2. Register on the client

```java
CuriosRendererRegistry.register(
    MyItems.FOCUS,
    FocusRenderer::new
);
```

Call this from client initialization, not common initialization.

## 3. Follow the model

`ICurioRenderer` provides:

- `translateIfSneaking`;
- `rotateIfSneaking`;
- `followHeadRotations`;
- `followBodyRotations`.

A head slot usually follows the head; a back slot usually follows the body and sneak pose.

## 4. Sync visual state

If the renderer needs server-controlled visual state:

- return true from `canSync`;
- write minimal data in `writeSyncData`;
- read it in `readSyncData`.

Persistent gameplay state belongs in item data, not sync-only data.

## Checklist

- Renderer registered during client initialization.
- `SlotContext.visible()` respected.
- Pose stack restored on every exit path.
- Functional and cosmetic contexts handled.
- Stack is not mutated while rendering.
- Behavior checked while standing, sneaking, and moving.

Slot icons and entity renderers are separate:

- slot icon: UI texture in slot JSON;
- worn rendering: `ICurioRenderer`.
