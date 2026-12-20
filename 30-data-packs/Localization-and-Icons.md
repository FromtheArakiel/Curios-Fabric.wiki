# Localization and icons

## Slot name

Native slots use:

```text
curiosfabric.identifier.<slot-id>
```

Example:

```json
{
  "curiosfabric.identifier.examplemod_focus": "Focus",
  "curiosfabric.modifiers.examplemod_focus": "Focus Slot"
}
```

Place language files under:

```text
assets/examplemod/lang/en_us.json
```

Provide other locales with translated keys.

## Slot icon

In slot JSON:

```json
{
  "icon": "examplemod:slot/focus"
}
```

Place the texture at:

```text
assets/examplemod/textures/slot/focus.png
```

The icon path omits `textures/` and `.png`.

## Missing name or icon

If the raw key appears in the UI:

- verify the slot's mapping ID;
- verify the active language file contains the key;
- reload resources.

If the icon is missing:

- verify the namespace and path;
- verify the PNG is inside the active mod or resource pack;
- check whether a compatibility bridge supplied the icon instead.
