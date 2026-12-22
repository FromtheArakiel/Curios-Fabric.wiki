# Installation and versioning

## Runtime dependencies

Install the matching Curios Fabric build for the target Minecraft version. The core mod declares
Fabric API and Gemini as required dependencies.

Optional integration libraries are not required for basic item, slot, or inventory functionality.

## Project artifacts

| Artifact | Contents |
|---|---|
| Curios Fabric core | API, slot managers, inventory, events, rendering, commands |
| `curiosfabric-compat` | Optional, version-specific upstream bridges |

Keep core and compat builds on the same supported Minecraft version.

## 26.1.2 requirements

| Requirement | Version |
|---|---|
| Minecraft | `26.1.2` |
| Java | `25` |
| Fabric Loader | `0.20.1` or newer |
| Fabric API | `0.155.3+26.1.2` |
| Gemini | `2.0.0` or newer |

Gemini provides the persistent entity component and the capability registry used by the 26.1.2
core. Install the matching Gemini build alongside Curios Fabric.

## Fabric entrypoints

### 1.20.1

The common initializer registers registries, events, commands, networking, and data-pack reload listeners. API consumers normally use `CuriosApi` or `CuriosDataProvider`.

### 1.21.1

In addition to `CuriosApi`, version 1.21.1 provides the `curiosfabric` entrypoint:

```json
{
  "entrypoints": {
    "curiosfabric": ["com.example.examplemod.ExampleCuriosEntrypoint"]
  }
}
```

The entrypoint can create slots, modify slots, and register slot extensions. See [API 1.21.1 overview](API-1.21.1-Overview).

### 26.1.2

The 26.1.2 core has no `CuriosEntrypoint` in the public `api` tree. Define slots and entity
assignments with JSON or `CuriosDataProvider`, register item-validity predicates with
`CuriosSlotTypes.registerPredicate`, and use `api.extensions` for slot presentation behavior.
The Fabric lifecycle adapter remains at `common.extension.CuriosEntrypoint`. See
[API 26.1.2 overview](API-26.1.2-Overview).

## Compatibility installation

Compatibility modules can be added as a separate mod matching the core's Minecraft and Curios
Fabric version. Core functionality remains available without it.

| Minecraft | Modules in `curiosfabric-compat` | Optional upstream input |
|---|---|---|
| 1.20.1 | Forge Curios, Accessories, Trinkets | Matching upstream mod version |
| 1.21.1 | NeoForge Curios, Accessories, Trinkets | Matching upstream mod version |
| 26.1.2 | Trinkets | Trinkets `4.0.1+26.1` or compatible |

For 26.1.2, the compat mod depends on Curios Fabric and Gemini 2.0.0. Trinkets remains optional;
when present, its slot definitions and entity assignments are mirrored into Curios Fabric.

## Versioning rules

- Match the full Minecraft version line.
- Use the matching API documentation when reading method signatures.
- Regenerate data packs after changing between native and compatibility namespaces.
