# Data generation in 1.20.1

Extend `dev.arakiel.curiosfabric.api.CuriosDataProvider`:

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
        createSlot("examplemod_focus")
            .size(1)
            .order(250)
            .icon(ResourceLocation.fromNamespaceAndPath(
                "examplemod", "slot/focus"))
            .addValidator(ResourceLocation.fromNamespaceAndPath(
                "curiosfabric", "tag"));

        createEntities("examplemod_player")
            .addPlayer()
            .addSlots("examplemod_focus");
    }
}
```

Generated paths:

```text
data/<modid>/curiosfabric/slots/<id>.json
data/<modid>/curiosfabric/entities/<id>.json
```

Native generation never writes to `data/<modid>/curios/`.

## Slot builder methods

```text
replace / order / size / operation
useNativeGui / addCosmetic / renderToggle
icon / dropRule / addValidator / addCondition
```

## Entity builder methods

```text
replace / addPlayer / addEntities / addSlots / addCondition
```

Use `createSlot` and `createEntities` when files need independent configuration. The current
`copySlot`/`copyEntities` helpers reuse the source builder instance.

## Related pages

- [Slot JSON reference](Slot-JSON-Reference)
- [Entity JSON reference](Entity-JSON-Reference)
- [Data generation in 1.21.1](API-1.21.1-Data-Generation)
