# Port from upstream Curios

For source you control, port to the native Curios Fabric API. Use Curios Fabric Compat only for
unmodified upstream mods or data packs.

## 1. Move data

Change:

```text
data/<namespace>/curios/slots
data/<namespace>/curios/entities
```

to:

```text
data/<namespace>/curiosfabric/slots
data/<namespace>/curiosfabric/entities
```

Core Curios Fabric does not scan the upstream directory. The 1.20.1 and 1.21.1 compat builds can
read it through their Curios-family bridges; the Trinkets-only 26.1.2 compat build does not.

## 2. Move item tags

Change the namespace:

```text
curios:<slot> -> curiosfabric:<slot>
curios:curio   -> curiosfabric:curio
```

Use the correct directory:

```text
1.20.1: tags/items
1.21.1: tags/item
26.1.2: tags/item
```

## 3. Change Java packages

Use:

```text
dev.arakiel.curiosfabric.api
```

Typical starting points:

```java
CuriosApi
ICurioItem
ICuriosItemHandler
CuriosRendererRegistry
CuriosDataProvider
```

Remove Forge/NeoForge capability and event-bus imports from native Fabric code.

## 4. Use static accessors

```java
Optional<ICuriosItemHandler> inventory =
    CuriosApi.getCuriosInventory(entity);

Optional<ICurio> behavior =
    CuriosApi.getCurio(stack);
```

## 5. Update attributes

### 1.20.1

- UUID identity;
- `ADDITION`, `MULTIPLY_BASE`, `MULTIPLY_TOTAL`;
- stack NBT storage.

### 1.21.1

- resource-location identity;
- `ADD_VALUE`, `ADD_MULTIPLIED_BASE`, `ADD_MULTIPLIED_TOTAL`;
- `CurioAttributeModifiers` component.

### 26.1.2

- `Identifier` identity;
- `ADD_VALUE`, `ADD_MULTIPLIED_BASE`, `ADD_MULTIPLIED_TOTAL`;
- `curiosfabric:attribute_modifiers` component;
- `CuriosDataComponents` and `CurioAttributeModifiers` from `api`;
- slot-capacity loot attributes use `curiosfabric:<slot>`.

## 6. Update events

1.20.1:

```java
CuriosEventBus.register(CurioEquipEvent.class, event ->
    event.setResult(EventResult.DENY)
);
```

1.21.1:

```java
CuriosEventBus.register(CurioCanEquipEvent.class, event ->
    event.setEquipResult(TriState.FALSE)
);
```

26.1.2 uses the same Curios event names, but `TriState` is `net.minecraft.util.TriState` and the
listener registration returns a Gemini `Subscription`.

Use the bus import matching the version:

- 1.20.1: `common.event.CuriosEventBus`
- 1.21.1: `api.event.CuriosEventBus`
- 26.1.2: `api.event.CuriosEventBus` (Gemini-backed)

## 7. Prefer data for slots

Port slot and entity definitions to `curiosfabric/` JSON or `CuriosDataProvider`.

On 1.21.1, code registration is available through the public `CuriosEntrypoint`. 26.1.2 removes it
from the `api` tree; prefer data packs, `CuriosDataProvider`, and
`CuriosSlotTypes.registerPredicate`. The Fabric-specific lifecycle adapter remains at
`common.extension.CuriosEntrypoint`, and slot presentation extensions remain under
`api.extensions`.

## 8. Decide whether compatibility is actually needed

Use `curiosfabric-compat` when:

- an unmodified add-on calls upstream Curios classes and the target version includes that bridge
  (1.20.1 or 1.21.1);
- an upstream `curios/` data pack must remain untouched on 1.20.1 or 1.21.1;
- Accessories or Trinkets already registered the slots and items on a version that includes the
  matching bridge.

Do not depend on bridge implementation classes in a newly ported native mod.

## Porting checklist

- Data moved to `curiosfabric/`.
- Tags moved to `curiosfabric:*`.
- Imports updated to the target version.
- Attribute ID/operation model updated.
- Event names and result enums updated.
- Renderer registered on the client.
- No Forge/NeoForge types left in common code.
