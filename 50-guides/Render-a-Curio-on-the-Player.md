# Render a curio on the player

## 1. Implement the renderer

## 1.20.1 and 1.21.1

Implement `ICurioRenderer` with the buffer-based signature:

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

## 3. Follow the model on 1.20.1 and 1.21.1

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

## 26.1.2 renderer

26.1.2 uses Minecraft's render-state and `SubmitNodeCollector` pipeline instead of the old
`MultiBufferSource` render signature. Registration is unchanged:

```java
CuriosRendererRegistry.register(
    MyItems.FOCUS,
    FocusRenderer::new
);
```

Implement `ICurioRenderer.HumanoidRender` for humanoid model rendering. It supplies default model
submission, foil handling, humanoid animation setup, and first-person hand rendering. The relevant
callback inputs include the render state, `SubmitNodeCollector`, render-layer parent, renderer
context, partial tick, and animation age.

See [Events and rendering in 26.1.2](API-26.1.2-Events-and-Rendering) for the current method
signatures and model example.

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
