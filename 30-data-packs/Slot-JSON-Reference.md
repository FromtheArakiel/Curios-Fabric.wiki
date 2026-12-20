# Slot JSON reference

## Path and identifier

```text
data/<namespace>/curiosfabric/slots/<slot-id>.json
```

The filename without `.json` is the slot identifier. Prefix custom filenames to avoid collisions:

```text
examplemod_focus.json -> slot ID examplemod_focus
```

## Example

```json
{
  "order": 250,
  "size": 1,
  "use_native_gui": true,
  "add_cosmetic": true,
  "render_toggle": true,
  "icon": "examplemod:slot/focus",
  "drop_rule": "ALWAYS_KEEP",
  "validators": [
    "curiosfabric:tag"
  ]
}
```

## Fields

| Field | Default | What it does |
|---|---|---|
| `replace` | `false` | Changes how this file merges with another definition |
| `order` | implementation default | Controls display position |
| `size` | `1` | Base number of slots |
| `operation` | `SET` | Uses `size` as `SET`, `ADD`, or `REMOVE` |
| `use_native_gui` | `true` | Shows/hides the type in the native GUI |
| `add_cosmetic` | `false` | Enables cosmetic stacks |
| `render_toggle` | `true` | Allows users to toggle rendering |
| `icon` | `curiosfabric:slot/empty_curio_slot` | Slot icon resource |
| `drop_rule` | `DEFAULT` | `DEFAULT`, `ALWAYS_DROP`, `ALWAYS_KEEP`, or `DESTROY` |
| `validators` | fallback to `curiosfabric:tag` | Item eligibility predicates |
| `fabric:load_conditions` | none | Skip this file unless conditions match |

## Common choices

### One ordinary slot

```json
{
  "size": 1,
  "icon": "examplemod:slot/focus",
  "validators": ["curiosfabric:tag"]
}
```

### Two slots with cosmetics and a custom order

```json
{
  "order": 250,
  "size": 2,
  "add_cosmetic": true,
  "render_toggle": true,
  "icon": "examplemod:slot/focus",
  "validators": ["curiosfabric:tag"]
}
```

### Accept any item

```json
{
  "size": 1,
  "validators": ["curiosfabric:all"]
}
```

`validators: []` does **not** mean unrestricted; it falls back to `curiosfabric:tag`.

## Valid values

- `size` must be `>= 0`.
- `operation` is one of `SET`, `ADD`, `REMOVE`.
- `drop_rule` is one of `DEFAULT`, `ALWAYS_DROP`, `ALWAYS_KEEP`, `DESTROY`.
- `validators` are ORed.

For files contributed by several mods or packs, see
[Merging, conditions, and order](Merging-Conditions-and-Order).
