---
title: "Blocked by Shield (Damage Condition Type)"
nav_title: "Blocked by Shield"
description: "Checks whether a shield blocked the hit, and how much damage it blocked."
order: 6
---

Passes when a shield blocked the hit. It can also check how much damage the shield blocked.

Type ID: `aea:blocked_by_shield`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `comparison` | [Comparison](https://0vergrown.github.io/Handbook/docs/datapack/data-types/comparison) | `">"` | How the blocked damage is compared with `compare_to`. |
| `compare_to` | Float | `0` | The amount of blocked damage to compare with. |

With the defaults, it passes when the shield blocked any damage.

> [!NOTE]
> Use it in `apoli:action_on_hit` and `apoli:action_when_hit`. Powers that change incoming damage run before the game checks for a shield, so there the blocked damage is always `0`.

## Examples

```json
{
    "type": "apoli:action_when_hit",
    "damage_condition": { "type": "aea:blocked_by_shield" },
    "attacker_action": {
        "type": "apoli:apply_effect",
        "effect": { "effect": "minecraft:slowness", "duration": 40 }
    }
}
```

Attackers are slowed for 2 seconds when the player blocks their hit.

```json
{
    "type": "apoli:action_on_hit",
    "damage_condition": {
        "type": "aea:blocked_by_shield",
        "comparison": "==",
        "compare_to": 0
    },
    "target_action": {
        "type": "apoli:set_on_fire",
        "duration": 3
    }
}
```

The player's hits set the target on fire, unless a shield blocks them.
