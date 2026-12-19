---
title: "Crafter Blocklist"
nav_title: "Crafter Blocklist"
description: "Stop Crafter blocks from making chosen recipes. Players can still craft them."
order: 9
---

A data pack can list recipes that the Crafter block can't make. Players can still craft them by hand.

## Adding a blocklist

Each blocklist is a JSON file in the pack's `aea/crafter_blocklist` folder. The file can have any name:

```text
my_pack/
└── data/
    └── example/
        └── aea/
            └── crafter_blocklist/
                └── relics.json
```

Every file from every pack counts. `/reload` reads them again.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `recipes` | Array of Strings | | The ids of the recipes to block. `*` stands for any text. |

Entries are recipe ids, not item ids. An entry without a namespace uses `minecraft`.

Recipes from an `apoli:recipe` power can be listed by the id written in the power.

## Example

```json
{
    "recipes": [
        "minecraft:golden_apple",
        "example:relics/*"
    ]
}
```

Crafters can't make golden apples or any recipe in the `example` pack's `relics` folder. Their screen shows no result for those recipes either.
