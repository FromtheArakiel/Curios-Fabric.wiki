# Installation and versioning

## Runtime dependencies

Install the matching Curios Fabric build for the target Minecraft version. The core mod declares Fabric API and Gemini as required dependencies.

Optional integration libraries are not required for basic item, slot, or inventory functionality.

## Project artifacts

| Artifact | Contents |
|---|---|
| Curios Fabric core | API, slot managers, inventory, events, rendering, commands |
| `curiosfabric-compat` | Optional Accessories, Trinkets, and Forge/NeoForge Curios bridges |

Keep core and compat builds on the same supported Minecraft version.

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

## Compatibility installation

Compatibility modules can be added as separate mods. They register generic extension providers and adapt source-specific behaviors. Core functionality remains available without them.

## Versioning rules

- Match the full Minecraft version line.
- Use the matching API documentation when reading method signatures.
- Regenerate data packs after changing between native and compatibility namespaces.
