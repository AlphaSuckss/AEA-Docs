---
title: "String (Entity Condition Type)"
nav_title: "String"
description: "Compares text, such as a string resource or the player's name."
order: 5
---

Compares a [string expression](/features/string_expressions) with another.

Type ID: `aea:string`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | [String Expression](/features/string_expressions) | | The text to check. |
| `comparison` | String | `"equals"` | One of `"equals"`, `"not_equals"`, `"contains"`, `"starts_with"`, `"ends_with"`, `"matches"` (a regex that must match the whole text), `"empty"` or `"not_empty"`. |
| `compare_to` | [String Expression](/features/string_expressions) | `""` | The text to compare with. Not used by `"empty"` and `"not_empty"`. |
| `ignore_case` | Boolean | `false` | Whether upper and lower case count as the same. |

## Examples

```json
{
    "type": "aea:string",
    "value": "${example:nickname}",
    "comparison": "equals",
    "compare_to": "${name}"
}
```

Passes while the player's nickname is still their own name.

```json
{
    "type": "aea:string",
    "value": "${mainhand_item}",
    "comparison": "ends_with",
    "compare_to": "_sword"
}
```

Passes while the player holds any sword.
