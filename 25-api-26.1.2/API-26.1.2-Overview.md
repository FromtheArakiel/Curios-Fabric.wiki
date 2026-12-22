# API 26.1.2 overview

Use this guide for Minecraft 26.1.2, Java 25, Fabric API `0.155.3+26.1.2`, and Gemini `2.0.0` or
newer.

All project-owned identifiers use the `curiosfabric` namespace. Native data, assets, capabilities,
data components, language keys, and slot-capacity attributes follow the same namespace.

## Public packages

```text
dev.arakiel.curiosfabric.api
dev.arakiel.curiosfabric.api.type
dev.arakiel.curiosfabric.api.event
dev.arakiel.curiosfabric.api.client
dev.arakiel.curiosfabric.api.common
dev.arakiel.curiosfabric.api.common.inventory
dev.arakiel.curiosfabric.api.common.loot
dev.arakiel.curiosfabric.api.common.slot
dev.arakiel.curiosfabric.api.extensions
```

Typical entry points:

| Task | Use |
|---|---|
| Query slots | `CuriosSlotTypes.getSlotType`, `getSlotTypes`, `getDefaultPlayerSlotTypes` |
| Query compatible slots for a stack | `CuriosSlotTypes.getItemSlotTypes` |
| Query an entity inventory | `CuriosApi.getCuriosInventory` or `CuriosCapability.getInventory` |
| Query item behavior | `CuriosApi.getCurio` |
| Add item behavior | `ICurioItem` and `CuriosApi.registerCurio` |
| Register a validator | `CuriosSlotTypes.registerPredicate` |
| Modify attributes | `CuriosDataComponents`, `CurioAttributeModifiers`, `CuriosApi.addModifier` |
| Generate slot/entity data | `CuriosDataProvider` |
| Listen to events | `CuriosEventBus` |
| Render a worn item | `CuriosRendererRegistry` and `ICurioRenderer` |

## Capabilities and storage

Entity inventory state is persisted by Gemini under the component key:

```text
curiosfabric:inventory
```

The core registers real Gemini capability providers:

| Capability ID | Context | Result |
|---|---|---|
| `curiosfabric:inventory` | Living entity | `ICuriosItemHandler` |
| `curiosfabric:item_handler` | Living entity | `IItemHandler` |
| `curiosfabric:item` | Item stack context | `ICurio` |

`CuriosCapability.INVENTORY`, `ITEM_HANDLER`, and `ITEM` are `CapabilityKey` instances created from
those IDs. The mod also supplies a low-priority adapter for Gemini's generic
`GeminiCapabilities.ITEM_STORAGE`; that adapter is a transport view, not Curios' canonical
identity.

```java
Optional<ICuriosItemHandler> inventory =
    CuriosCapability.getInventory(player);
```

## Slot definitions

Ordinary slot registration is data-driven:

```json
{
  "order": 250,
  "size": 1,
  "use_native_gui": true,
  "add_cosmetic": true,
  "render_toggle": true,
  "icon": "examplemod:slot/focus",
  "drop_rule": "ALWAYS_KEEP",
  "validators": ["curiosfabric:tag"]
}
```

Place it at:

```text
data/examplemod/curiosfabric/slots/examplemod_focus.json
```

26.1.2 has no `CuriosEntrypoint` in the public `api` tree. Use data generation or JSON for ordinary
slot definitions. The Fabric lifecycle adapter remains available as
`dev.arakiel.curiosfabric.common.extension.CuriosEntrypoint`; slot presentation extensions remain
public under `api.extensions`.

## Built-in validators

| Validator | Meaning |
|---|---|
| `curiosfabric:tag` | Checks the native slot tag, generic `curio` tag, and external mappings |
| `curiosfabric:all` | Accepts every stack |
| `curiosfabric:none` | Rejects every stack |

For stack-data checks, register a predicate:

```java
CuriosSlotTypes.registerPredicate(
    Identifier.fromNamespaceAndPath("examplemod", "charged_focus"),
    (slotContext, stack) -> stack.hasFoil()
);
```

```json
{
  "validators": [
    "curiosfabric:tag",
    "examplemod:charged_focus"
  ]
}
```

Validators use OR semantics.

## Main changes from 1.21.1

- `ResourceLocation` becomes `Identifier`.
- Curios capabilities use Gemini's real registry under `curiosfabric:*`.
- Attribute modifiers use the `curiosfabric:attribute_modifiers` data component.
- Events dispatch through Gemini and return a `Subscription`.
- Client rendering uses `SubmitNodeCollector` and entity render states.
- Loot APIs move to `api.common.loot` and `api.common.slot`.
- `DropRule` is `api.common.DropRule`, not a nested `ICurio` enum.

## Next steps

- [Items and inventory](API-26.1.2-Items-and-Inventory)
- [Events and rendering](API-26.1.2-Events-and-Rendering)
- [Data generation](API-26.1.2-Data-Generation)
- [Changes from 1.21.1](API-1.21.1-vs-26.1.2)
