---
title: "Set String Resource (Entity Action Type)"
nav_title: "Set String Resource"
description: "Stores text in a string resource: plain text, a name, an item, an origin or anything a string expression can read."
order: 4
---

Stores text in a [string resource](/powers/string_resource) the entity has. The value is a [string expression](/features/string_expressions), so it can be plain text or built from the player's name, what they hold, their origin, stored data or other strings.

Type ID: `aea:set_string_resource`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `resource` | Identifier | | The `aea:string_resource` power to set. |
| `value` | [String Expression](/features/string_expressions) | | The new text. |

The resource's `min_length` and `max_length` apply. Nothing happens if the entity does not have the power.

## Examples

```json
{
    "type": "aea:set_string_resource",
    "resource": "example:nickname",
    "value": "Sir ${name}"
}
```

```json
{
    "type": "aea:set_string_resource",
    "resource": "example:last_item",
    "value": "${mainhand_name}"
}
```

Stores the name of the held item.

```json
{
    "type": "apoli:action_on_sending_message",
    "entity_action": {
        "type": "aea:set_string_resource",
        "resource": "example:last_word",
        "value": "${find(message, '[a-zA-Z]+$')}"
    }
}
```

Keeps the last word of each chat message the player sends.

```json
{
    "type": "aea:set_string_resource",
    "resource": "example:nickname",
    "value": "${gui_text('example:rename', 'name_box')}"
}
```

Stores what the player typed in the `name_box` text box of the `example:rename` `apoli:gui` power, for example from a button's action.

## Bi-entity actions

To store something about another entity, put this action in `apoli:actor_action` or `apoli:target_action` and add `target_` or `actor_` in front of the variable.

```json
{
    "type": "apoli:actor_action",
    "action": {
        "type": "aea:set_string_resource",
        "resource": "example:last_target",
        "value": "${target_uuid}"
    }
}
```

Stores the target's UUID on the actor, for example from `apoli:action_on_hit`. Use `apoli:target_action` with `${actor_uuid}` to store the actor's UUID on the target instead.
