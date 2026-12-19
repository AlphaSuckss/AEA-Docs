---
title: "Modify Durability Loss (Power Type)"
nav_title: "Modify Durability Loss"
description: "Changes or cancels the durability items lose while the entity uses or wears them."
order: 11
---

Changes or cancels the durability an item loses while the entity with the power uses or wears it. Tools, weapons, armor and shields are all covered.

Type ID: `aea:modify_durability_loss`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `item_condition` | [Item Condition](https://0vergrown.github.io/Handbook/docs/datapack/item-conditions) | _optional_ | Limits which items are affected. |
| `modifier` | [Attribute Modifier](https://0vergrown.github.io/Handbook/docs/datapack/data-types/attribute-modifier) | _optional_ | Changes the durability lost. |
| `modifiers` | Array of [Attribute Modifiers](https://0vergrown.github.io/Handbook/docs/datapack/data-types/attribute-modifier) | _optional_ | Like `modifier`, for more than one. |
| `before_unbreaking` | Boolean | `false` | Applies the power before the Unbreaking enchantment instead of after it. |
| `only_when_breaking` | Boolean | `false` | Only applies to a loss that would break the item. |
| `min_durability` | Integer | `0` | Durability the item always keeps. With `1` or more, using the item can't break it. |
| `entity_action` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the entity when the power changed the loss. |
| `item_action` | [Item Action](https://0vergrown.github.io/Handbook/docs/datapack/item-actions) | _optional_ | Runs on the item when the power changed the loss. Does not run if the item broke anyway. |

## Fractions

Durability is lost in whole points, so a fraction is the chance of one more point. Most uses cost 1 point. With a modifier of `-0.15` that becomes 0.85: the item loses 1 point 85% of the time and nothing the other 15%. The actions only run in that 15%.

> [!NOTE]
> Unbreaking can cancel a loss on its own. The power then has nothing to change, and its actions do not run, unless `before_unbreaking` is `true`.

## Examples

```json
{
    "type": "aea:modify_durability_loss",
    "item_condition": {
        "type": "apoli:ingredient",
        "ingredient": { "tag": "minecraft:pickaxes" }
    },
    "modifier": { "operation": "multiply_total", "amount": -0.15 }
}
```

Pickaxes have a 15% chance to lose no durability.

```json
{
    "type": "aea:modify_durability_loss",
    "only_when_breaking": true,
    "min_durability": 1,
    "entity_action": {
        "type": "apoli:play_sound",
        "sound": "minecraft:block.anvil.land"
    }
}
```

Items stay at 1 durability instead of breaking, with a sound each time one is saved.
