# Configuration

Curios Fabric uses Gemini configuration files under:

```text
config/curiosfabric/common.toml
config/curiosfabric/server.toml
```

The same keys are used by the maintained 1.20.1, 1.21.1, and 26.1.2 cores.

## Common configuration

`common.toml` defines global slot types through the `slots` string list:

```toml
slots = [
  "id=examplemod_focus;size=1;operation=SET;order=250;use_native_gui=true;add_cosmetic=true;render_toggle=true;icon=examplemod:slot/focus;drop_rule=ALWAYS_KEEP"
]
```

Supported keys:

| Key | Required | Meaning |
|---|---|---|
| `id` | Yes | Slot identifier |
| `size` | No | Slot count |
| `operation` | No | `SET`, `ADD`, or `REMOVE`; default `SET` |
| `order` | No | Display order |
| `use_native_gui` | No | Show in the native Curios interface |
| `add_cosmetic` | No | Enable cosmetic stacks |
| `render_toggle` | No | Allow render toggling |
| `icon` | No | Slot icon identifier |
| `drop_rule` | No | `DEFAULT`, `ALWAYS_DROP`, `ALWAYS_KEEP`, or `DESTROY` |

Declaring a slot supplies its type. It does not by itself assign that slot to players or other
entities. Use an entity JSON file to assign it.

## Server configuration

`server.toml` controls gameplay and presentation:

| Key | Default | Meaning |
|---|---|---|
| `keep_curios` | `DEFAULT` | `ON` keeps slots through death, `OFF` drops them, `DEFAULT` follows `keepInventory` |
| `minimum_columns` | `1` | Minimum columns used by Curios pages; range 1-8 |
| `max_slots_per_page` | `24` | Slots shown per page before pagination; range 1-48 |
| `right_click_equip_blacklist` | empty | Full item registry names that cannot auto-equip on use |

Example:

```toml
minimum_columns = 1
max_slots_per_page = 24
keep_curios = "DEFAULT"
right_click_equip_blacklist = [
  "examplemod:sealed_ring"
]
```

Apply configuration changes through a restart or the config reload mechanism provided by your
Gemini version.

## Related pages

- [Commands and player interface](Commands-and-Player-Interface)
- [Data-pack overview](Data-Pack-Overview)
