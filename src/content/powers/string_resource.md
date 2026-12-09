---
title: "String Resource (Power Type)"
nav_title: "String Resource"
description: "Stores a piece of text on the entity, such as a nickname or a chosen word."
order: 10
---

Stores a piece of text on the entity. Read it anywhere a [string expression](/features/string_expressions) works by writing the power's id, such as `${example:nickname}`, and change it with [`aea:set_string_resource`](/actions/set_string_resource).

The text is saved with the entity and stays through death and rejoining. A player's own strings are also sent to their game, so text drawn there, like item tooltips and power names, can show them.

Type ID: `aea:string_resource`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `start_value` | [String Expression](/features/string_expressions) | `""` | The text the power starts with when it is first gained. |
| `min_length` | Integer | `0` | The shortest text allowed. Shorter text is not stored: the old text stays, `on_change` does not run and `on_invalid` runs. |
| `max_length` | Integer | _no limit_ | The longest text allowed. Longer text is cut to fit. Text is never longer than 21845 characters. |
| `on_change` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs after the text changes. Setting the same text again does not count. |
| `on_invalid` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs when text is refused for being shorter than `min_length`. |

A translation from `translate(...)` is stored as a translation, so every player reads it in their own language.

## Examples

```json
{
    "type": "aea:string_resource",
    "start_value": "${name}",
    "min_length": 2,
    "max_length": 16,
    "on_change": {
        "type": "apoli:execute_command",
        "command": "tellraw @s \"Your nickname is now ${quote(example:nickname)}\""
    },
    "on_invalid": {
        "type": "apoli:execute_command",
        "command": "tellraw @s \"That nickname is too short\""
    }
}
```

Saved as `example:nickname`. It starts as the player's name and holds 2 to 16 characters.
