# API 1.21.1 vs 26.1.2

Minecraft 26.1.2 changes both upstream Curios APIs and the JDK/Minecraft platform. Treat this as a
source migration, not a recompile.

## Migration table

| Area | 1.21.1 | 26.1.2 |
|---|---|---|
| Java | 21 | 25 |
| Gemini | 1.x | `>=2.0.0` |
| Resource type | `ResourceLocation` | `Identifier` |
| Curios resources | `curiosfabric` core IDs | `curiosfabric` for data, assets, components, and capabilities |
| Inventory storage | Gemini entity component | Gemini entity component `curiosfabric:inventory` |
| Capability facade | Static Fabric helpers | Real Gemini providers keyed by `curiosfabric:*` |
| Modifier storage | `CurioAttributeModifiers` component | `curiosfabric:attribute_modifiers` component |
| Modifier ID | `ResourceLocation` | `Identifier` |
| Event transport | Curios facade | Gemini-backed `CuriosEventBus` returning `Subscription` |
| Change event | `CurioChangeEvent` | `CurioChangeEvent.Item` / `.State` |
| Drop rule | nested `ICurio.DropRule` | `api.common.DropRule` |
| Slot attribute predicate | `SlotPredicate` | `api.common.slot.SlotTypePredicate` for modifier metadata |
| Advancement slot condition | `curiosfabric:slot` | `curiosfabric:slot` |
| Loot function | `common.util` | `api.common.loot.SetCurioAttributesFunction` |
| Renderer input | buffers and model parameters | `SubmitNodeCollector` and entity render state |
| Slot entrypoint | public API-tree `CuriosEntrypoint` | no API-tree entrypoint; Fabric adapter is in `common.extension` |
| Slot extensions | `api.extensions` | `api.extensions` with Fabric-specific registration lifecycle |

## Platform substitutions

The 26.1.2 public API aligns with NeoForge Curios at the class and method level where the
underlying platform allows it. The intentional substitutions are:

| NeoForge Curios 26.1.2 | Curios Fabric 26.1.2 |
|---|---|
| NeoForge `IItemHandler` / `IItemHandlerModifiable` | `api.type.inventory.IItemHandler` / `IItemHandlerModifiable` |
| NeoForge event superclasses and mod bus | `CuriosEventBus`, `ICuriosEvent`, `ICancellableCuriosEvent` |
| NeoForge `ICondition` | Fabric `ResourceCondition` |
| NeoForge capability handles | Gemini `CapabilityKey` and capability providers |
| NeoForge `ValueIOSerializable` | Explicit serialization methods on the Curios interfaces |

## Inventory migration

1.21.1:

```java
CuriosApi.getCuriosInventory(player).ifPresent(inventory ->
    inventory.findFirstCurio(MyItems.FOCUS)
);
```

26.1.2 keeps the high-level call, but also exposes the real Gemini capability:

```java
CuriosCapability.getInventory(player).ifPresent(inventory ->
    inventory.findFirstCurio(MyItems.FOCUS)
);
```

Both resolve the same per-entity component-backed inventory.

## Attribute migration

1.21.1:

```java
ResourceLocation id =
    ResourceLocation.fromNamespaceAndPath("examplemod", "focus_armor");
```

26.1.2:

```java
Identifier id =
    Identifier.fromNamespaceAndPath("examplemod", "focus_armor");

CuriosDataComponents.updateCurioAttributeModifiers(
    stack,
    Attributes.ARMOR,
    new AttributeModifier(id, 2.0D, AttributeModifier.Operation.ADD_VALUE),
    "ring"
);
```

## Event migration

Use `CuriosEventBus.register` and keep the returned handle if the listener must be unregistered:

```java
Subscription subscription = CuriosEventBus.register(
    CurioCanEquipEvent.class,
    event -> event.setEquipResult(TriState.FALSE)
);
```

`TriState` is now Minecraft's `net.minecraft.util.TriState`.

## Porting checklist

1. Switch to Java 25 and Gemini 2.0.
2. Replace `ResourceLocation` with `Identifier`.
3. Replace direct capability assumptions with Gemini capability providers.
4. Move modifier code to `CuriosDataComponents` and `CurioAttributeModifiers`.
5. Rename change-event listeners to `CurioChangeEvent.Item` or `.State`.
6. Update renderers to render-state and `SubmitNodeCollector` APIs.
7. Replace API-tree slot entrypoints with data packs, providers, and slot predicates. Slot
   extensions remain in `api.extensions`; on Fabric their lifecycle adapter lives in
   `common.extension.CuriosEntrypoint`.
8. Keep native data under `curiosfabric/` and tags under `curiosfabric:*`.

## See also

- [API 26.1.2 overview](API-26.1.2-Overview)
- [Data-pack version differences](Data-Pack-Version-Differences)
- [Port from upstream Curios](Port-from-Upstream-Curios)
