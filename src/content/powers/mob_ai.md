---
title: "Mob AI (Power Type)"
nav_title: "Mob AI"
description: "Gives a mob new goals and targets, removes vanilla ones, and controls what it may attack. On a player, the goals take over."
order: 2
---

Changes the behaviour of the mob that has the power. It can add goals such as following, fleeing or attacking, remove the mob's vanilla goals, stop it from ever targeting certain entities, and set its attack damage.

Type ID: `aea:mob_ai`

Give it to a mob the same way as any other power, for example with `/power grant`. Everything it changed is put back when the power is removed, or while the power's `condition` does not hold. It works on players too: see [On players](#on-players).

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `remove` | String or Array of Strings | `[]` | Vanilla goals to take away from the mob. See [Remove categories](#remove-categories). |
| `goals` | Array of [goals](#goals) | `[]` | Goals to add. |
| `targets` | Array of [target goals](#target-goals) | `[]` | Target goals to add. These decide what the mob attacks. |
| `never_target` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | The mob can never attack an entity that passes this condition. The actor is the mob and the target is the other entity. |
| `attack_damage` | Float | _optional_ | Sets the mob's attack damage to this value. |
| `reapply_interval` | Integer | `20` | How often, in ticks, the goals listed in `remove` are removed again in case the mob added them back. `0` removes them only once. |

> [!NOTE]
> Mobs that cannot normally attack, such as cows, have no attack damage. When the power sets `attack_damage` or adds an `aea:melee_attack` goal, the mob is given a base attack damage of 2.

## Remove categories

| Value | Removes |
| --- | --- |
| `all` | Every goal and target goal, and stops the mob's brain. |
| `goals` | Every goal, but no target goals. |
| `targets` | Every target goal. |
| `brain` | Stops the mob's brain. See the note below. |
| `wander` | Walking around at random. |
| `look_around` | Looking around at random. |
| `look_at` | Looking at players and other entities. |
| `melee` | Melee attacks. |
| `ranged` | Bow, crossbow and other ranged attacks. |
| `follow_owner` | A pet following its owner. |
| `panic` | Running away after being hurt. |
| `flee` | Avoiding certain entities, such as a creeper avoiding cats. |
| `swim` | Floating up in water. |
| `revenge` | Targeting whatever hurt the mob. |

A value that contains a `.` is read as the Java class name of a goal, for example `net.minecraft.world.entity.ai.goal.TemptGoal`, and removes goals of that class. Class names written for 1.20.1 Fabric are translated for common vanilla goals.

> [!NOTE]
> Villagers, piglins, axolotls and some other mobs are driven by a brain instead of goals. The named categories have no effect on them. Use `"remove": "brain"` to stop their vanilla behaviour. Goals added by this power still run on them.

## Goals

Every goal has a `type`. The `aea:` prefix is optional, so `"wander"` and `"aea:wander"` are the same. These two fields are shared:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | Integer | _varies_ | Lower numbers win when two goals want to control the mob at once. Each goal lists its default. |
| `condition` | [Entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/entity-conditions) | _optional_ | The goal only runs while the mob passes this condition. Not used by `aea:custom`. |

`aea:wander`, `aea:melee_attack` and `aea:flee` need a mob that can walk a path. They are skipped on mobs that cannot, such as slimes and ghasts.

### `aea:wander`

Walks to random places nearby. Default priority `6`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `speed` | Float | `1.0` | Speed multiplier while walking. |
| `interval` | Integer | `120` | Average ticks between walks. |
| `horizontal_range` | Integer | `10` | How far away, in blocks, a destination may be. |
| `vertical_range` | Integer | `7` | How far up or down a destination may be. |

### `aea:look_around`

Looks in random directions while idle. Default priority `8`. It has no fields of its own.

### `aea:look_at`

Looks at the nearest matching entity for a few seconds. Default priority `7`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `range` | Float | `8.0` | How close the entity has to be. |
| `chance` | Float | `0.02` | Chance each tick that the mob starts looking. |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | Which entities the mob looks at. The actor is the mob. |

### `aea:melee_attack`

Chases the mob's current target and hits it. Default priority `2`. The goal does not pick a target itself, so add a [target goal](#target-goals) as well.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `speed` | Float | `1.0` | Speed multiplier while chasing. |
| `pause_when_idle` | Boolean | `false` | When `true`, the mob keeps the attack going after its path to the target runs out, instead of giving up. |
| `attack_cooldown` | Integer | `0` | Ticks between hits. `0` keeps the usual timing: a mob hits once a second, and a player hits as soon as their weapon is fully charged. |

### `aea:follow`

Follows the mob's owner or the nearest matching entity. Default priority `4`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | String | `"owner"` | `"owner"` follows the mob's owner, if it has one. `"nearest"` follows the nearest matching entity. |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | Which entities may be followed. The actor is the mob. |
| `speed` | Float | `1.0` | Speed multiplier while following. |
| `start_distance` | Float | `6.0` | The mob starts following once the leader is at least this far away. |
| `stop_distance` | Float | `2.5` | The mob stops once it is this close. |
| `range` | Float | `16.0` | With `"nearest"`, how far the mob looks for someone to follow. It gives up when the leader is more than twice this far away. |
| `teleport_distance` | Float | `0.0` | The mob teleports to the leader when it falls this far behind. `0` never teleports. |

### `aea:flee`

Runs away from the nearest matching entity. Default priority `1`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `range` | Float | `8.0` | How close an entity has to be for the mob to flee. |
| `speed` | Float | `1.0` | Speed multiplier while fleeing. |
| `fast_speed` | Float | `1.25` | Speed multiplier while the entity is within 7 blocks. |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | Which entities the mob flees from. The actor is the mob. Without it, the mob flees from every living entity. |

### `aea:custom`

A goal built from conditions and actions. Default priority `3`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `controls` | Array of Strings | `[]` | What the goal takes over while it runs: `move`, `look`, `jump` or `target`. Two goals that use the same control cannot run at the same time. |
| `start_condition` | [Entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/entity-conditions) | _optional_ | The goal starts when the mob passes this condition. |
| `continue_condition` | [Entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/entity-conditions) | _optional_ | The goal keeps running while the mob passes this condition. Defaults to `start_condition`. |
| `start_action` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the mob when the goal starts. |
| `tick_action` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the mob while the goal is running. |
| `stop_action` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the mob when the goal stops. |
| `interval` | Integer | `1` | Ticks between runs of `tick_action`. |
| `duration` | Integer | `0` | The goal stops after this many ticks. `0` means no limit. |
| `cooldown` | Integer | `0` | Ticks the goal waits after stopping before it can start again. |

### `aea:target_action`

Runs actions when the mob's current target is a certain distance away, then waits out a cooldown. Use one per ability, for example a ranged attack from far away and a close-range one up close. Default priority `2`. The goal does not pick a target itself, so add a [target goal](#target-goals) as well.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `min_distance` | Float | `0.0` | The target has to be at least this many blocks away. |
| `max_distance` | Float | `16.0` | The target has to be at most this many blocks away. |
| `must_see` | Boolean | `true` | The mob needs a line of sight to the target. |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | Checked before the actions run. The actor is the mob and the target is its target. |
| `entity_action` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the mob. |
| `bientity_action` | [Bi-entity Action](https://0vergrown.github.io/Handbook/docs/datapack/bientity-actions) | _optional_ | Runs with the mob as the actor and its target as the target. |
| `cooldown` | Integer | `20` | Ticks before the goal can run again. |
| `controls` | Array of Strings | `[]` | What the goal takes over while it runs, as for `aea:custom`. With `look`, the mob faces the target. |
| `duration` | Integer | `0` | Ticks the goal keeps its `controls` after the actions run, for example to stand still and face the target while casting. |

Distance is measured between the mob's and the target's feet. Two of these goals can run on the same tick, so give them ranges that don't overlap if only one should fire.

## Target goals

Target goals go in `targets` and share the `priority` and `condition` fields described under [Goals](#goals).

### `aea:target`

Targets the nearest matching entity. Default priority `2`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `range` | Float | _optional_ | How far the mob looks for a target. Defaults to the mob's follow range. |
| `must_see` | Boolean | `true` | The mob needs a line of sight to pick a target, and drops it after 3 seconds out of sight. |
| `interval` | Integer | `10` | Average ticks between searches for a target. |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | Which entities may be targeted. The actor is the mob. |

### `aea:retaliate`

Targets whatever last hurt the mob. Default priority `1`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_condition` | [Bi-entity Condition](https://0vergrown.github.io/Handbook/docs/datapack/bientity-conditions) | _optional_ | Which attackers the mob fights back against. The actor is the mob. |
| `alert_others` | Boolean | `false` | Nearby mobs of the same type that have no target join the fight. |
| `alert_range` | Float | `10.0` | How far away those mobs can be. |

## Player goals

These goals go in `goals` like the others, but only do something on players. On a mob they are skipped. They use the player's own hands: blocks take as long to break as they would for the player, with the best tool in their inventory, and placed blocks come out of their inventory. Each also takes a `speed` field, which players ignore, since they walk and sprint at their own pace.

### `aea:goto`

Travels to a position. Default priority `4`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x` | Float | | Where to go. |
| `y` | Float | | |
| `z` | Float | | |
| `range` | Float | `1.0` | How close counts as there, in blocks across. |

If there is no way there, the goal waits 5 seconds and looks again.

### `aea:mine`

Finds blocks nearby, mines them and picks up what drops. Default priority `5`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `blocks` | String or Array of Strings | `[]` | Block IDs and `#tags` to mine. |
| `block_condition` | [Block Condition](https://0vergrown.github.io/Handbook/docs/datapack/block-conditions) | _optional_ | Only blocks that pass this are mined. Without `blocks`, any block that passes it is. |
| `search_range` | Integer | `32` | How far to look, in blocks. At most `64`. |
| `amount` | Integer | `0` | Stops after mining this many. `0` means no limit. |
| `collect` | Boolean | `true` | Picks up the drops after each block. |

The goal needs `blocks` or `block_condition`, or it does nothing. Blocks with no open side are skipped unless [Mob Pathing](/powers/mob_pathing) has `allow_break`, which lets the player dig to them. A block it can't get to is left alone for 30 seconds.

### `aea:collect`

Walks over items lying nearby to pick them up. Default priority `4`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `item_condition` | [Item Condition](https://0vergrown.github.io/Handbook/docs/datapack/item-conditions) | _optional_ | Only items that pass this are picked up. |
| `range` | Float | `16.0` | How far to look. At most `64`. |

Items the player has no room for are ignored.

### `aea:farm`

Harvests grown crops, replants them, plants empty farmland, and picks up the harvest. Default priority `5`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `range` | Integer | `16` | How far to look. At most `64`. |
| `replant` | Boolean | `true` | Replants what it harvests, from the seeds the player picked up or carries. |
| `collect` | Boolean | `true` | Picks up the harvest. |

It handles wheat, carrots, potatoes, beetroots and other crops, nether wart, sugar cane (leaving the bottom block), and pumpkins and melons growing off a stem. Empty farmland and soul sand get planted when the player has seeds for them.

### `aea:explore`

Keeps travelling toward chunks the player hasn't been in, preferring to keep going the way they were heading. Default priority `7`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `distance` | Integer | `64` | How far ahead each leg goes, in blocks. At least `16`, at most `256`. |

### `aea:tunnel`

Digs a straight tunnel the way the player faces when the goal starts. Default priority `5`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | Integer | `32` | How long, in blocks. |
| `width` | Integer | `1` | How wide, from `1` to `5`. |
| `height` | Integer | `2` | How tall, from `2` to `5`. |

The tunnel stops at liquids and blocks the player can't break. Holes in the floor are filled with the `throwaway` blocks of [Mob Pathing](/powers/mob_pathing) when it has `allow_place`; otherwise the tunnel stops there. It is dug once: the goal doesn't start again after it finishes.

## On players

On a player, the power takes over while it is active. Its goals walk, look, jump, sprint, swim and fight for the player, the same way [mind control](/actions/mind_control) takes a player over, and the player's own movement, attack, use, hotbar, drop and swap-hands keys do nothing. Chat and commands still work. The player gets their controls back when the power is removed or its `condition` stops holding.

- Melee hits are the player's own: they swing the item they are holding, from as far as they can reach.
- `attack_damage` sets the player's attack damage.
- Goal conditions and actions, `never_target` and the `bientity_condition` fields use the player as the actor.
- [Mob Pathing](/powers/mob_pathing) on the same player changes the routes they take.
- Players move like players: they jump gaps (sprinting for the wider ones), climb ladders and vines, swim, open doors and gates, and drop down ledges. With [Mob Pathing](/powers/mob_pathing) they can also dig through blocks and build bridges and pillars.
- The player's own game steers and turns the camera along the route, so the movement is smooth.
- `remove` does nothing, since players have no vanilla goals.
- `aea:follow` with `"target": "owner"` finds nobody, and `alert_others` on `aea:retaliate` has no effect.
- While the player is mind controlled, the mind control wins. The power takes over again when it ends.
- Spectators are left alone.

## Examples

```json
{
    "type": "aea:mob_ai",
    "remove": ["panic", "wander"],
    "attack_damage": 6,
    "goals": [
        {
            "type": "aea:melee_attack",
            "speed": 1.4
        },
        {
            "type": "aea:wander",
            "speed": 0.8
        }
    ],
    "targets": [
        {
            "type": "aea:retaliate",
            "alert_others": true
        },
        {
            "type": "aea:target",
            "range": 12,
            "bientity_condition": {
                "type": "apoli:target_condition",
                "condition": {
                    "type": "apoli:entity_type",
                    "entity_type": "minecraft:zombie"
                }
            }
        }
    ]
}
```

Turns a passive mob into a guard. It stops panicking, hunts zombies within 12 blocks, fights back when hurt along with others of its kind, and deals 6 damage per hit.

```json
{
    "type": "aea:mob_ai",
    "never_target": {
        "type": "apoli:target_condition",
        "condition": {
            "type": "apoli:entity_type",
            "entity_type": "minecraft:player"
        }
    }
}
```

The mob keeps its vanilla behaviour but never attacks players.

```json
{
    "type": "aea:mob_ai",
    "condition": {
        "type": "apoli:status_effect",
        "effect": "minecraft:nausea"
    },
    "goals": [
        {
            "type": "aea:wander",
            "interval": 20,
            "speed": 1.2
        }
    ]
}
```

Given to a player: while they have nausea, they stagger around on their own and can't steer.

```json
{
    "type": "aea:mob_ai",
    "goals": [
        {
            "type": "aea:melee_attack"
        },
        {
            "type": "aea:target_action",
            "max_distance": 2,
            "cooldown": 60,
            "bientity_action": {
                "type": "apoli:damage",
                "amount": 12,
                "damage_type": "minecraft:player_attack"
            }
        },
        {
            "type": "aea:target_action",
            "min_distance": 2,
            "max_distance": 10,
            "cooldown": 100,
            "controls": ["look"],
            "duration": 10,
            "bientity_action": {
                "type": "apoli:damage",
                "amount": 6,
                "damage_type": "minecraft:magic"
            }
        }
    ],
    "targets": [
        {
            "type": "aea:retaliate"
        }
    ]
}
```

Fights back when hurt. Up close it hits for 12 every 3 seconds, and from 2 to 10 blocks away it stops to face the target and hits it from range every 5 seconds. Swap the actions for your own abilities.
