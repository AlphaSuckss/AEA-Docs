---
title: "Minecart Speed (Entity Action Type)"
nav_title: "Minecart Speed"
description: "Raises one minecart's top speed on rails, past vanilla's 8 blocks a second."
order: 6
---

Sets how fast a minecart can go on rails. Vanilla stops every minecart at 8 blocks a second, however hard it's pushed. This sets a new top speed for one cart. The cart still gets up to speed the usual way, for example on powered rails.

Type ID: `aea:minecart_speed`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `max_speed` | Float | | Top speed in blocks a second, from `0` to `40`. `8` is vanilla's speed. |
| `duration` | Integer | _optional_ | How long it lasts, in ticks. Left out, it lasts until the action sets the cart's speed again. |

Run it on the minecart itself, or on an entity riding one to change the cart it rides. The speed is saved with the cart. `40` is the most because vanilla never moves a minecart more than 2 blocks a tick.

## Examples

```json
{
    "type": "aea:minecart_speed",
    "max_speed": 30,
    "duration": 600
}
```

Run on a player in a minecart, the cart can reach 30 blocks a second for 30 seconds.
