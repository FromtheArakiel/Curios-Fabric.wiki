# Commands and player interface

## Opening the inventory

The default key mapping opens or closes the Curios inventory. Users can change it in Minecraft's
controls screen.

The tab system and model-adjacent access button lead to the same authoritative Curios inventory.
Slots are grouped into pages with at most 24 slots per page.

## Commands

Commands require permission level 2:

```mcfunction
/curiosfabric
```

### Shared commands

```mcfunction
/curiosfabric list
/curiosfabric set <slot> <player> [amount]
/curiosfabric add <slot> <player> [amount]
/curiosfabric remove <slot> <player> [amount]
/curiosfabric clear <player> [slot]
/curiosfabric drop <player> [slot]
/curiosfabric reset <player>
```

Meanings:

| Command | Effect |
|---|---|
| `list` | Print effective slot order and contributors |
| `set` | Set a slot type to an exact count |
| `add` | Add slots |
| `remove` | Remove slots |
| `clear` | Delete functional and cosmetic contents |
| `drop` | Clear contents and drop them at the player |
| `reset` | Rebuild the player's handler from current definitions |

## Replace an equipped item

All maintained versions support:

```mcfunction
/curiosfabric replace <slot> <index> <player> with <item> [count]
```

`<index>` is zero-based. This replaces the exact functional stack and does not merge like a
shift-click.

1.20.1 additionally supports source-copy branches. They are not present in the 1.21.1 or 26.1.2
command tree:

```mcfunction
/curiosfabric replace <slot> <index> <player> from block <pos> <sourceSlot> [modifier]
/curiosfabric replace <slot> <index> <player> from entity-vanilla <source> <sourceSlot> [modifier]
/curiosfabric replace <slot> <index> <player> from entity-curios <sourceSlot> <sourceIndex> <source> [modifier]
```

These copy from the source without consuming it.

## Common examples

```mcfunction
/curiosfabric list
/curiosfabric add ring @s 1
/curiosfabric clear @s
/curiosfabric reset @s
/curiosfabric replace ring 0 @s with minecraft:diamond
```

## Related page

- [Troubleshooting](Troubleshooting)
