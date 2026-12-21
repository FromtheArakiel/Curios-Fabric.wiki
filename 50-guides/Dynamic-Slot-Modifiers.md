# Dynamic slot modifiers

Use slot modifiers to add or remove capacity without directly resizing the stack handler.

## From an equipped item

### 26.1.2

```java
Identifier id =
    Identifier.fromNamespaceAndPath("examplemod", "focus_extra_ring");

CuriosApi.addSlotModifier(
    stack,
    "ring",
    id,
    1.0,
    AttributeModifier.Operation.ADD_VALUE,
    "examplemod_focus"
);
```

### 1.21.1

```java
ResourceLocation id =
    ResourceLocation.fromNamespaceAndPath("examplemod", "focus_extra_ring");

CuriosApi.addSlotModifier(
    stack,
    "ring",
    id,
    1.0,
    AttributeModifier.Operation.ADD_VALUE,
    "examplemod_focus"
);
```

### 1.20.1

```java
UUID id = UUID.fromString(
    "9ee7a9a1-5c33-4d8e-90b6-38e6dafb7b5f");

CuriosApi.addSlotModifier(
    stack,
    "ring",
    "focus_extra_ring",
    id,
    1.0,
    AttributeModifier.Operation.ADDITION,
    "examplemod_focus"
);
```

The first slot ID is the capacity being changed. The last slot ID is where the item must be worn.

## From gameplay code

26.1.2:

```java
inventory.addTransientSlotModifier(
    "ring",
    Identifier.fromNamespaceAndPath("examplemod", "ritual_bonus"),
    2.0,
    AttributeModifier.Operation.ADD_VALUE
);
```

1.21.1:

```java
inventory.addTransientSlotModifier(
    "ring",
    ResourceLocation.fromNamespaceAndPath("examplemod", "ritual_bonus"),
    2.0,
    AttributeModifier.Operation.ADD_VALUE
);
```

1.20.1:

```java
inventory.addTransientSlotModifier(
    "ring",
    UUID.fromString("e4f2cc90-ae0a-4dc6-b07f-a1a8f8d6b7a4"),
    "ritual_bonus",
    2.0,
    AttributeModifier.Operation.ADDITION
);
```

Transient modifiers disappear on deserialization. Use `addPermanentSlotModifier` only for
progression that must be saved.

## Rules

- Use the same stable modifier identity on client and server.
- Prefer item-contributed modifiers for item effects.
- Remove a modifier with the exact identity used to add it.
- Let Curios clamp final size to zero.
- Do not grow or shrink `IDynamicStackHandler` directly.

After a capacity change, `SlotModifiersUpdatedEvent` reports the affected slot types so UI and
client state can refresh.
