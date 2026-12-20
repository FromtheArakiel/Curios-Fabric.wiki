# Loading lifecycle

## Overview

```mermaid
flowchart TD
    A[Mod initialization] --> B[Registries and compatibility bridges]
    B --> C[Load slot JSON files]
    C --> D[Load entity JSON files]
    D --> E[Build entity inventories]
    E --> F[Server sync to client]
    G[Data-pack reload] --> C
    C --> H[Revalidate inventory sizes]
    H --> F
```

## Initialization

1. Core registries and item/event hooks initialize.
2. Gemini events and compatibility extension providers initialize.
3. Compatibility bridges may publish mirrored slot candidates.
4. Slot data files are loaded.
5. Entity files are loaded after slot data.
6. Player and in-world entity inventories are created from the resulting map.

## Reload

On a data-pack reload:

1. Slot JSON is reloaded first.
2. Entity JSON reloads with an explicit dependency on the slot reload.
3. Compatibility sources refresh independently.
4. Client and server synchronize the finalized slot and entity maps.
5. Open inventories revalidate dynamic sizes and rebuild their menus when required.

## Dynamic slot changes

Slot modifiers can add or remove capacity at runtime.

- Base size comes from the slot definition.
- Permanent and transient modifiers change the per-entity handler size.
- Minimized size is zero.
- Shrinking removes stack capacity using the configured loss behavior.
- Open normal and tabbed Curios menus are refreshed from synchronized state.

See [Dynamic slot modifiers](Dynamic-Slot-Modifiers).

## Client synchronization

The client receives:

- finalized slot definitions
- entity-to-slot assignments
- per-entity stacks, cosmetics, render flags, and size changes
- icon/id translations

Client data managers are read-only reflections of server state.

## Failure behavior

- Invalid slot JSON is logged and skipped.
- Invalid entity references are logged and skipped.
- Data files whose Fabric load conditions fail are skipped.
- A failed optional compatibility bridge does not disable the native core.
