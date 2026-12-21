# Source-aware names

Slots can originate from Curios Fabric or a bridged system. Source metadata lets a bridged slot
keep its familiar upstream name without adding bridge-specific code to the core.

## Convention

| Origin | Typical slot-name key |
|---|---|
| Native Curios Fabric | `curiosfabric.identifier.<mapping-id>` |
| Forge/NeoForge Curios | `curios.identifier.<mapping-id>` |
| Accessories | Resolved through Accessories translation keys |
| Trinkets | `trinkets.slot.<group>.<slot>` from the original path |

When a Trinkets default path is merged into an existing Curios default slot, the slot keeps the
Curios source and uses its Curios name key. For example, `head/hat` and `head/face` both map to the
Curios `head` slot, so that slot uses the Curios `head` translation rather than either Trinkets
name.

Trinkets slots that remain custom, such as `feet/shoes` and `feet/aglet`, keep their original
group/path and resolve keys such as `trinkets.slot.feet.shoes` and `trinkets.slot.feet.aglet`.

For a native slot:

```json
{
  "curiosfabric.identifier.examplemod_focus": "Focus",
  "curiosfabric.modifiers.examplemod_focus": "Focus Slot"
}
```

The slot's runtime identifier may be prefixed for compatibility, while its mapping identifier keeps
the original semantic name. For example, an Accessories slot can have runtime ID
`accessories_custom_name` while still resolving its upstream display name.

On versions that include the Accessories bridge, the `accessories_` prefix is for uniqueness and
storage. Players should see a translated name, not the raw prefixed key.

## When a name is missing

Check:

1. the slot still exists in the active slot table;
2. native data uses `curiosfabric.identifier.<mapping-id>`;
3. the language JSON is valid and contains the active locale;
4. a bridged slot's upstream translation exists for the installed upstream version.

`/curiosfabric list` shows the runtime identifier and source.

## Item-tag names

Native item tags always use the `curiosfabric` namespace:

```text
curiosfabric:<slot-id>
curiosfabric:curio
```

The tag namespace does not change to the namespace of the mod that defined the slot. For slot
`examplemod_focus`, publish `curiosfabric:examplemod_focus`.

## Related pages

- [Localization and icons](Localization-and-Icons)
- [Compatibility architecture](Compatibility-Architecture)
