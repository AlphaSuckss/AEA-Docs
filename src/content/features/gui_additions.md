---
title: "GUI Additions"
nav_title: "GUI Additions"
description: "Hover and right click actions on GUI buttons, and a GUI element that draws Bedrock geo models."
order: 10
---

AEA adds two things to Apoli's `apoli:gui` menus: two more actions on buttons, and the `aea:model` element.

## Button actions

`apoli:button` takes two more fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action_on_hover` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the player once each time the mouse, or the keyboard focus, moves onto the button. It runs again only after the mouse leaves and comes back. It runs even while `press_condition` doesn't pass. |
| `action_on_right_press` | [Entity Action](https://0vergrown.github.io/Handbook/docs/datapack/entity-actions) | _optional_ | Runs on the player when the button is right clicked. Like a left press, it needs `press_condition` to pass and waits out the button's `cooldown`, which both presses share. |

Both run on the server, with the same slider and text box values as the button's other actions.

```json
{
    "type": "apoli:button",
    "x": 10,
    "y": 10,
    "text": "Heatblast",
    "action_on_hover": {
        "type": "apoli:execute_command",
        "command": "scoreboard players set @s shown 1"
    },
    "action_on_press": {
        "type": "apoli:execute_command",
        "command": "function mypack:transform/heatblast"
    },
    "action_on_right_press": {
        "type": "apoli:execute_command",
        "command": "function mypack:info/heatblast"
    }
}
```

## Model element

Type ID: `aea:model`

Draws one or more Bedrock geo models in a box, the way `apoli:entity` draws an entity. The models come from resource packs, in the same folders `apoli:custom_model_render` reads them from.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `layers` | [Layer](#layers) or Array of [Layers](#layers) | | The models to draw, over each other. |
| `follow_mouse` | Boolean | `true` | Turns the model toward the mouse, like `apoli:entity`. |
| `spin` | Float | `0` | Turns the model around, in degrees per tick. `18` is one turn a second. |
| `scale` | Float | _optional_ | Size, in pixels per block. Left out, the model fits the box. |

It also takes the fields every element has: `x`, `y`, `width` and `height` (both `50` by default), `anchor`, `relative_to`, `gui_scale_lock`, `condition` and `tooltip`.

### Layers

A layer has the fields of `apoli:custom_model_render` in geometry mode, with the same meaning and formats:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model_location` | [Identifier](https://0vergrown.github.io/Handbook/docs/datapack/data-types/identifier) | | The geo model, for example `mypack:heatblast` for `assets/mypack/geo/heatblast.geo.json`. |
| `texture_location` | [Identifier](https://0vergrown.github.io/Handbook/docs/datapack/data-types/identifier) | | The model's texture. |
| `render_type` | String | `"translucent"` | How the texture is drawn, such as `translucent` or `emissive`. |
| `red`, `green`, `blue`, `alpha` | Float | `1` | Tints the layer. |
| `scale` | Float | `1` | Scales this layer. |
| `animations` | Animations | _optional_ | Animations to play. Their conditions are checked on the player looking at the menu. |
| `scroll_speed` | Float | `0` | Scrolls the texture, as in `apoli:custom_model_render`. |
| `offset` | Vector | `[0, 0, 0]` | Moves the layer. |

When the box fits the model, it fits the first layer whose model has loaded.

```json
{
    "type": "aea:model",
    "x": 80,
    "y": 10,
    "width": 60,
    "height": 60,
    "spin": 3,
    "follow_mouse": false,
    "tooltip": "Heatblast",
    "layers": [
        {
            "model_location": "mypack:heatblast",
            "texture_location": "mypack:textures/entity/heatblast.png",
            "animations": {
                "animation": "mypack:heatblast",
                "name": "animation.heatblast.idle",
                "loop": true
            }
        },
        {
            "model_location": "mypack:heatblast",
            "texture_location": "mypack:textures/entity/heatblast_glow.png",
            "render_type": "emissive"
        }
    ]
}
```
