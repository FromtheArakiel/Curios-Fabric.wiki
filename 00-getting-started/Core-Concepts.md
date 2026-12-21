# Core concepts

Curios Fabric separates definitions, live inventory state, item behavior, and rendering.

## Slot type

A **slot type** describes one named kind of accessory slot. It specifies:

- identifier and optional source metadata
- icon and order
- default size and native-GUI visibility
- cosmetic and render-toggle support
- validators deciding which items may enter
- drop rule

Slot types are data-driven and are exposed through `ISlotType`.

## Entity assignment

Entity JSON binds slot types to entity types. A player normally receives the standard slots from the bundled player entity definition.

An entity slot map is separate from a slot type: the same slot type can be assigned to players and other living entities.

## Stacks handler

`ICurioStacksHandler` owns one slot type on one entity. It contains:

- equipped stacks (`IDynamicStackHandler`)
- cosmetic stacks
- render states
- slot-size modifiers
- active-state/access behavior
- synchronized size and metadata

Increasing a slot type from two to three slots changes this handler, not the global slot type definition for every entity.

## Inventory handler

`ICuriosItemHandler` is the complete Curios inventory of one living entity. It exposes all stacks handlers, search helpers, equipped item views, modifiers, and serialization.

`CurioInventoryCapability` is the normal implementation and is backed by the entity inventory data component/storage.

## Slot context

`SlotContext` describes a specific operation:

- slot identifier
- living entity
- slot index
- cosmetic flag
- render visibility

An item can hold `canEquip`, `canUnequip`, attribute, or rendering hooks that take a `SlotContext`.

## Slot result

`SlotResult` pairs a `SlotContext` with an `ItemStack`. Queries such as `findFirstCurio` and `findCurios` return this value.

## Item behavior

`ICurioItem` is the modern item-facing behavior interface. It receives the active `ItemStack` together with `SlotContext`.

`ICurio` is the resolved behavior attached to a particular stack. It is responsible for equip/unequip callbacks, state changes, sync data, drop rules, and equipped bonuses.

## Validators

A validator is a named predicate deciding whether a stack is valid for a slot. Slot JSON references validator IDs.

The native built-ins are:

- `curiosfabric:all`
- `curiosfabric:none`
- `curiosfabric:tag`

Multiple validators use OR semantics.

## Native and external sources

Native definitions use the `curiosfabric` namespace. Depending on the Minecraft version,
compatibility providers can contribute mirrored slots whose original definitions belong to
Accessories, Trinkets, or upstream Curios data. The 26.1.2 compat build currently provides the
Trinkets bridge only.

The core consumes source-agnostic slot and entity models; compatibility details live in separate bridge modules.

## Inventory storage backend

All maintained versions store per-entity Curios inventory state through Gemini's entity-component
API under the component key:

```text
curiosfabric:inventory
```

`CuriosFabricEntityComponents` is declared under the Gemini
`gemini:components-entity` entry point. `CuriosCapability` and `CuriosApi` are the public access
facades over that storage; callers do not need to construct or register Gemini components
themselves.

On 26.1.2, `CuriosCapability` also registers real Gemini capability providers. The capability IDs
are `curiosfabric:inventory`, `curiosfabric:item_handler`, and `curiosfabric:item`.

## Logical side

Most inventory operations exist on both logical sides, but authoritative changes occur on the server and synchronize to clients. Client-only rendering must not mutate gameplay state.
