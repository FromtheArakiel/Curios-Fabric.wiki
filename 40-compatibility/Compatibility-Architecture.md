# Compatibility architecture

Compatibility is optional and lives in a separate Fabric mod:

| Property | Value |
|---|---|
| Mod name | Curios Fabric Compat |
| Mod ID | `curiosfabric-compat` |
| Package | `dev.arakiel.curiosfabric.compat` |
| Dependency | `curiosfabric` |
| Source trees | `compat1.20.1/`, `compat1.21.1/`, `compat26.1.2/` |

Installing only `curiosfabric` must leave native slots, inventories, data packs, commands, events,
and rendering functional.

## What the bridges do

### Accessories

Available in the 1.20.1 and 1.21.1 compat builds.

Reads Accessories' final loaded slot model and contributes it to Curios Fabric.

- Known slots keep canonical IDs.
- Other names are normalized and prefixed with `accessories_`.
- Item matching, hooks, rendering, tags, and UI guards are bridged.
- The bridge does not reparse Accessories JSON as Curios JSON.

### Trinkets

Available in all maintained compat builds. The 26.1.2 build targets Trinkets 4.

- Preserves the original group/path for matching and renderer lookup.
- Mirrors entity assignments and item behavior.
- Relates Trinkets tags to native Curios Fabric tags.
- Delegates rendering to Trinkets' renderer when available.
- On 26.1.2, reads global definitions from Trinkets' slot loader, reads entity bindings from its
  entity slot loader, bridges Trinkets 4 data components and callbacks, and exposes Curios storage
  as a live `TrinketAttachment`.
- Global Trinkets slot definitions are mirrored independently of entity assignments; an entity
  receives a slot only when Trinkets' entity data binds it to that entity type.
- Disables Trinkets' own inventory UI and dynamic menu slots while Curios Fabric owns the screen.

### Forge Curios / NeoForge Curios

The module name depends on the target version:

| Minecraft | Upstream |
|---|---|
| 1.20.1 | Forge Curios |
| 1.21.1 | NeoForge Curios |

This module is not present in the Trinkets-only 26.1.2 compat build.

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
- consuming upstream Curios helper classes on 1.20.1 or 1.21.1;
- retaining slots or items registered by an available bridge (Accessories on 1.20.1/1.21.1,
  Trinkets on all maintained versions);
- loading an unmodified upstream Curios data pack on 1.20.1 or 1.21.1.

Do not compile new native integrations against bridge implementation classes.

## Version rule

Never swap compat jars or copy bridge sources across versions. Upstream APIs, helper signatures,
optional types, and Minecraft classes differ, and the module set itself is version-specific.

## Related pages

- [Port from upstream Curios](Port-from-Upstream-Curios)
- [Source-aware names](Source-Aware-Names)
