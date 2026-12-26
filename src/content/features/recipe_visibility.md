---
title: "Recipe Visibility"
nav_title: "Recipe Visibility"
description: "Hide crafting recipes in recipe viewers from players who don't have a power."
order: 10
---

Recipe viewers such as REI, JEI and EMI, and the recipe book, only show a player the recipes the server sends. AEA leaves out crafting recipes that aren't for that player. What they can craft doesn't change.

Recipes from `apoli:recipe` powers are hidden from players without the power. This needs no setup.

A data pack can also hide ordinary crafting recipes, which anyone can still craft, from players without a chosen power.

## Hiding recipes

Each file is a JSON file in the pack's `aea/recipe_visibility` folder. The file can have any name:

```text
my_pack/
└── data/
    └── example/
        └── aea/
            └── recipe_visibility/
                └── runes.json
```

Every file from every pack counts. `/reload` reads them again.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `recipes` | Array of Strings | | The ids of the recipes to hide. `*` stands for any text. |
| `power` | Identifier | | Players with this power see the recipes. A suppressed power doesn't count. |

Entries are recipe ids, not item ids. An entry without a namespace uses `minecraft`.

A recipe listed in several files shows for players with any of their powers.

Only crafting recipes can be hidden. Smelting, smithing, stonecutting and other recipes always show.

When a player gains or loses the power, their recipe list updates within about 3 seconds.

## Example

```json
{
    "recipes": [
        "example:runes/*"
    ],
    "power": "example:rune_reader"
}
```

Only players with `example:rune_reader` see the recipes in the `example` pack's `runes` folder.
