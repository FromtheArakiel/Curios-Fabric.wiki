# Data generation in 26.1.2

Extend `dev.arakiel.curiosfabric.api.CuriosDataProvider`.

```java
public final class ExampleData extends CuriosDataProvider {
    public ExampleData(
        PackOutput output,
        CompletableFuture<HolderLookup.Provider> registries
    ) {
        super("examplemod", output, registries);
    }

    @Override
    public void generate(HolderLookup.Provider registries) {
        ISlotData focus = createSlot("examplemod_focus")
            .size(1)
            .order(250)
            .icon(Identifier.fromNamespaceAndPath(
                "examplemod", "slot/focus"))
            .addValidator(CuriosResources.resource("tag"));

        createEntities("examplemod_player")
            .addPlayer()
            .addSlots("examplemod_focus");

        tag(focus).add(MyItems.FOCUS);
    }
}
```

Generated paths:

```text
data/examplemod/curiosfabric/slots/examplemod_focus.json
data/examplemod/curiosfabric/entities/examplemod_player.json
data/curiosfabric/tags/item/examplemod_focus.json
```

Native generation never writes to `data/<namespace>/curios/`.

## Slot builder

`createSlot(id)` returns `ISlotData`:

```text
replace / order / size / operation
useNativeGui / addCosmetic / renderToggle
icon / dropRule / addValidator / addCondition
addEntity / addEntities
```

Use `CuriosResources.resource(...)` for project-owned identifiers. For example,
`CuriosResources.resource("tag")` returns `curiosfabric:tag`.

`operation(String)` accepts the slot-data merge operation `"ADD"` or `"SET"`. It intentionally does
not take `AttributeModifier.Operation`; that enum describes attribute calculations, while slot data
describes how slot capacity is merged.

Use `addEntity(EntityType<?>...)` or `addEntities(TagKey<EntityType<?>>...)` to embed default entity
coverage in a slot entry. Separate entity files remain easier to inspect and override.

## Entity builder

`createEntities(id)` returns `IEntitiesData`:

```text
replace / addPlayer / addEntities
addPresetSlots / addAllPresetSlots
addSlots / addCondition
```

`addSlots("ring", "charm")` references existing slot IDs. The overload accepting `ISlotData` writes
inline slot definitions into the entity entry; prefer a separate slot file unless an inline
definition is intentional.

## Tag generation

```java
tag("ring").add(MyItems.FOCUS);
tag(focus).add(MyItems.FOCUS);
```

Both generate tags in the `curiosfabric` namespace. The second call uses the slot builder's ID.

## Copy helpers

Unlike 1.20.1 and 1.21.1, 26.1.2 copies mutable builder state:

```java
ISlotData source = createSlot("examplemod_focus")
    .size(1)
    .order(100);

ISlotData copy = copySlot("examplemod_focus_b", "examplemod_focus");
copy.order(200);
```

Changing `copy` does not mutate `source`. The same applies to `copyEntities`.

## Conditions

Fabric `ResourceCondition` values are serialized under `fabric:load_conditions`:

```java
createSlot("examplemod_patch")
    .addCondition(ResourceConditions.allModsLoaded("examplepatch"));
```

Use the condition factory names exposed by the installed Fabric API version.

## Builder validation

- Provide slot IDs explicitly to `createSlot` and entity IDs explicitly to `createEntities`.
- Set `order` explicitly when stable placement matters.
- Prefer `curiosfabric:all` for unrestricted slots; an omitted or empty validator list falls back to
  `curiosfabric:tag`.
- Verify generated files with `/curiosfabric list` after starting or reloading the server.

## Related pages

- [Items and inventory in 26.1.2](API-26.1.2-Items-and-Inventory)
- [Slot JSON reference](Slot-JSON-Reference)
- [Entity JSON reference](Entity-JSON-Reference)
