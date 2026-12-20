# Compatibility architecture

Compatibility is optional and lives in a separate Fabric mod:

| Property | Value |
|---|---|
| Mod name | Curios Fabric Compat |
| Mod ID | `curiosfabric-compat` |
| Package | `dev.arakiel.curiosfabric.compat` |
| Dependency | `curiosfabric` |
| Source trees | `compat1.20.1/`, `compat1.21.1/` |

Installing only `curiosfabric` must leave native slots, inventories, data packs, commands, events,
and rendering functional.

## What the bridges do

### Accessories

Reads Accessories' final loaded slot model and contributes it to Curios Fabric.

- Known slots keep canonical IDs.
- Other names are normalized and prefixed with `accessories_`.
- Item matching, hooks, rendering, tags, and UI guards are bridged.
- The bridge does not reparse Accessories JSON as Curios JSON.

### Trinkets

Reads Trinkets' registered groups and slots.

- Preserves the original group/path for matching and renderer lookup.
- Mirrors entity assignments and item behavior.
- Relates Trinkets tags to native Curios Fabric tags.
- Delegates rendering to Trinkets' renderer when available.

### Forge Curios / NeoForge Curios

The module name depends on the target version:

| Minecraft | Upstream |
|---|---|
| 1.20.1 | Forge Curios |
| 1.21.1 | NeoForge Curios |

This is the only bridge that registers upstream data directories:

```text
curios/slots
curios/entities
```

Without the Curios-family bridge, Curios Fabric core does not scan those directories.

The bridge adapts upstream item behavior, helper/facade calls, renderers, tags, and optional
menu/button integration.

## Core boundary

The core understands generic concepts:

- slot source metadata;
- additional data directories;
- source-aware naming and tag relations;
- generic item assignments, behavior, entity bindings, and renderers;
- bridge health and resource dependencies.

The core does not know Accessories containers, Trinkets slot references, or Forge/NeoForge
capability classes. The compat mod supplies those through a service-discovered extension.

## Using compatibility from a new mod

Use the native Curios Fabric API when porting a mod you control:

```text
data/<namespace>/curiosfabric/slots
data/<namespace>/curiosfabric/entities
curiosfabric:<slot> item tags
```

Use Curios Fabric Compat when:

- running an unmodified upstream add-on;
- consuming upstream Curios helper classes;
- retaining slots or items registered by Accessories or Trinkets;
- loading an unmodified upstream Curios data pack.

Do not compile new native integrations against bridge implementation classes.

## Version rule

Never swap the two compat jars or copy bridge sources across versions. Upstream APIs, helper
signatures, optional types, and Minecraft classes differ.

## Related pages

- [Port from upstream Curios](Port-from-Upstream-Curios)
- [Source-aware names](Source-Aware-Names)
