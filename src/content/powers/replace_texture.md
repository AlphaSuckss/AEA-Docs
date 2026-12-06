---
title: "Replace Texture (Power Type)"
nav_title: "Replace Texture"
description: "Changes how blocks, items, entities and other textures look, always or only when a condition passes."
order: 9
---

Changes how textures look. A swap can replace one texture, every texture of an item or block, or a whole group of textures matched by a pattern. Swaps in `textures` always apply, and swaps in `rules` only apply to the items, blocks or entities that pass the rule's condition. By default only the power holder sees them.

No images are edited. Models are pointed at a different texture, so modded blocks and items, resource packs, animated textures and the new texture's own `_n` and `_s` maps all keep working. New textures can ship in the data pack with [data pack assets](/features/data_pack_assets).

Type ID: `aea:replace_texture`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `textures` | Object | _optional_ | Swaps that always apply. Each key is what to replace and each value is what to use instead. See [Keys](#keys) and [Values](#values). |
| `rules` | Array of Objects | _optional_ | Swaps that only apply when their condition passes. See [Rules](#rules). |
| `seen_by` | String | `"holder"` | `"holder"`: only the power holder sees the swaps. `"everyone"`: every player sees them on the holder's own body and on the items the holder holds or wears. |
| `priority` | Integer | `0` | When two of these powers swap the same texture, the one with the higher priority wins. |
| `overlay` | Boolean | `false` | Draws the new block and item textures on top of the old ones instead of in their place. See [Overlays](#overlays). |

At least one of `textures` and `rules` has to be set.

## Keys

| Key | Example | Replaces |
| --- | --- | --- |
| A texture | `"block/stone"` | That texture everywhere it is used. `"minecraft:textures/block/stone.png"` works too. |
| An item or block | `"minecraft:diamond_sword"` | The textures of that item or block, wherever it is drawn. |
| A tag | `"#minecraft:logs"` | The textures of every item or block in the tag. |
| A pattern | `"block/(oak\|birch)_planks"` | Every texture whose ID matches the regular expression. Its value can use the pattern's groups as `$1`, `$2` and so on. |

A key without a namespace uses `minecraft`.

## Values

A value is a texture ID, such as `"mypack:item/cursed_sword"`.

For an item or block key, the value can also be an object that gives each of the model's own texture names its own texture:

```json
"#minecraft:logs": {
    "side": "mypack:block/charred_log",
    "end": "mypack:block/charred_log_top"
}
```

Textures used on blocks and items have to be in the `block` or `item` folder of `textures`, since those are the folders the game puts in the block atlas.

Some textures are stitched into an atlas of their own, and a replacement has to come from the same folder:

| Textures | Folder |
| --- | --- |
| Chests | `entity/chest` |
| Signs and hanging signs | `entity/signs` |
| Beds | `entity/bed` |
| Shulker boxes | `entity/shulker` |
| Banner and shield patterns | `entity/banner`, `entity/shield` |
| Decorated pots | `entity/decorated_pot` |
| Paintings | `painting` |
| Particles | `particle` |
| GUI sprites, such as hearts and hunger | `gui/sprites` |
| Effect icons | `mob_effect` |
| Map icons | `map/decorations` |

For example, `"entity/chest/normal": "minecraft:entity/chest/christmas"` works, but a chest can't use a texture from `block`.

## Rules

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `textures` | Object | | The swaps, written the same way as the power's own `textures`. |
| `item_condition` | [Item Condition](https://0vergrown.github.io/Handbook/docs/datapack/item-conditions) | _optional_ | The swaps only apply to items that pass. |
| `block_condition` | [Block Condition](https://0vergrown.github.io/Handbook/docs/datapack/block-conditions) | _optional_ | The swaps only apply to placed blocks that pass. |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | The swaps only apply to entities that pass. The actor is the power holder and the target is the entity being drawn. For an item, the target is the entity holding or wearing it. |

A rule only changes what its condition can check. A rule with a `block_condition` only changes placed blocks, and a rule with an `item_condition` only changes items.

Item and bi-entity conditions are checked every frame. Block conditions are checked when the chunk is drawn, so a block changes when it or a block next to it changes, not every tick.

## See-through blocks

A solid block given a texture with clear pixels, such as a plank given the diamond sword texture, is see-through where the texture is clear. The blocks behind it still show. It is still a full block to walk into, and it still blocks light.

## Overlays

With `"overlay": true`, the original texture is kept and the new one is drawn over it, so only the new texture's clear pixels let the original show. A mostly clear texture of moss or cracks, swapped onto `"block/.*"`, puts it on every block. The overlay is not tinted, so it keeps its own colors on grass and leaves.

Overlays only work on blocks and items. Textures that are drawn once, such as entity skins, chests, particles and the fire on burning mobs, keep their original look.

## Notes

- Textures that are drawn on their own, such as the sun, the moon, the end sky and entity skins, can only be swapped with a texture key or a pattern.
- Swaps without a condition apply to those textures too. Swaps with a condition only apply to blocks, items, entities and block entities such as chests, since a condition needs something to check. A `block_condition` checks a block entity's block, and an `item_condition` checks an item with its own renderer, such as a trident or a shield.
- Entity Texture Features gives some mobs a random texture with its own name. A swap of `entity/zombie/zombie` only changes the zombies that use the normal texture.
- If a new texture does not exist, the original is kept and a warning is logged once.
- Up to 64 swaps can be active on one entity at a time.

## Examples

```json
{
    "type": "aea:replace_texture",
    "textures": {
        "block/stone": "mypack:block/dark_stone",
        "block/(oak|birch)_planks": "minecraft:block/$1_log",
        "environment/sun": "mypack:environment/red_sun"
    }
}
```

Stone looks dark, oak and birch planks look like their logs, and the sun is red. Only the power holder sees it.

```json
{
    "type": "aea:replace_texture",
    "rules": [
        {
            "textures": {
                "minecraft:diamond_sword": "mypack:item/cursed_sword"
            },
            "item_condition": {
                "type": "apoli:enchantment",
                "enchantment": "minecraft:sharpness",
                "comparison": ">=",
                "compare_to": 1
            }
        },
        {
            "textures": {
                "#minecraft:logs": {
                    "side": "mypack:block/charred_log",
                    "end": "mypack:block/charred_log_top"
                }
            },
            "block_condition": {
                "type": "apoli:height",
                "comparison": "<",
                "compare_to": 0
            }
        },
        {
            "textures": {
                "entity/zombie/zombie": "mypack:entity/zombie_rotting"
            },
            "bientity_condition": {
                "type": "apoli:distance",
                "comparison": "<",
                "compare_to": 6
            }
        }
    ]
}
```

Diamond swords with Sharpness look cursed, logs below y 0 look charred, and zombies within 6 blocks of the power holder look rotten.

```json
{
    "type": "aea:replace_texture",
    "textures": {
        "minecraft:oak_planks": "minecraft:item/diamond_sword"
    }
}
```

Oak planks show a diamond sword, with the blocks behind them showing through.

```json
{
    "type": "aea:replace_texture",
    "overlay": true,
    "textures": {
        "block/.*": "mypack:block/rot"
    }
}
```

Every block has the rot texture drawn over it.
