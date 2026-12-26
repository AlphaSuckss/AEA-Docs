---
title: "Extra Block Ticks (Block Action Type)"
nav_title: "Extra Block Ticks"
description: "Speeds up one block entity, such as a furnace or a modded machine, for a while."
order: 5
---

Makes the block entity at the block tick more often for a while: a furnace smelts faster, a brewing stand brews faster, and a modded machine runs faster. Unlike Apoli's `tick_rate`, it speeds up only this one block, not the whole chunk.

Type ID: `aea:extra_block_ticks`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `extra_ticks` | Integer | `1` | How many extra times it ticks each tick, from `0` to `64`. `3` makes it run 4 times as fast. `0` ends a boost early. |
| `duration` | Integer | `20` | How long it lasts, in ticks. |

Running it again on the same block replaces the boost there. It works only on blocks whose block entity ticks; on any other block it does nothing. A boost ends early if the block is broken, and it isn't saved, so it also ends when the world closes.

## Examples

```json
{
    "type": "aea:extra_block_ticks",
    "extra_ticks": 3,
    "duration": 3600
}
```

The block ticks 4 times as fast for 3 minutes.
