# Curios Fabric Wiki

Curios Fabric provides data-driven accessory slots, item behavior, entity inventories, rendering,
commands, and an optional compatibility mod for Accessories, Trinkets, and Forge/NeoForge Curios.

> [!IMPORTANT]
> Minecraft 1.20.1 and 1.21.1 have separate API signatures. Use the page matching your version.

## Start from a task

| I want to... | Read |
|---|---|
| Create a new accessory slot | [Create a custom slot](Create-a-Custom-Slot) |
| Make an item wearable in a slot | [Add an item to a slot](Add-an-Item-to-a-Slot) |
| Run behavior while an item is equipped | [API 1.20.1](API-1.20.1-Overview) or [API 1.21.1](API-1.21.1-Overview) |
| Query or mutate a player's equipped items | [Items and inventory 1.20.1](API-1.20.1-Items-and-Inventory) or [Items and inventory 1.21.1](API-1.21.1-Items-and-Inventory) |
| Add or remove slots dynamically | [Dynamic slot modifiers](Dynamic-Slot-Modifiers) |
| Draw an item on the player model | [Render a curio on the player](Render-a-Curio-on-the-Player) |
| Generate slot/entity JSON | [Data generation 1.20.1](API-1.20.1-Data-Generation) or [Data generation 1.21.1](API-1.21.1-Data-Generation) |
| Use a loot function on generated items | [Loot functions](Loot-Functions) |
| Use or diagnose compatibility | [Compatibility architecture](Compatibility-Architecture) or [Troubleshooting](Troubleshooting) |
| Port an upstream Curios mod | [Port from upstream Curios](Port-from-Upstream-Curios) |

## Choose a version

| Version | API | Key differences |
|---|---|---|
| Minecraft 1.20.1 | [API guide](API-1.20.1-Overview) | UUID modifiers, `common.inventory`, `EventResult` |
| Minecraft 1.21.1 | [API guide](API-1.21.1-Overview) | Data-component modifiers, `api.type.inventory`, `TriState`, slot entrypoints |

For a side-by-side table, see [API differences](API-1.20.1-vs-1.21.1).

## Native data namespace

Native Curios Fabric content uses:

```text
data/<namespace>/curiosfabric/slots/<slot-id>.json
data/<namespace>/curiosfabric/entities/<file>.json
data/curiosfabric/tags/items/<slot-id>.json   # 1.20.1
data/curiosfabric/tags/item/<slot-id>.json    # 1.21.1
```

Core Curios Fabric does not scan upstream `data/<namespace>/curios/`. The separate
`curiosfabric-compat` mod owns those upstream directories.

A complete first example is in [Data-pack examples](Data-Pack-Examples).

## Project layout

| Directory | Purpose |
|---|---|
| `1.20.1/` | Minecraft 1.20.1 core |
| `1.21.1/` | Minecraft 1.21.1 core |
| `compat1.20.1/` | Forge Curios, Accessories, and Trinkets compatibility |
| `compat1.21.1/` | NeoForge Curios, Accessories, and Trinkets compatibility |

If you are unsure where to begin, read [Core concepts](Core-Concepts), then follow the guide for
your immediate task.
