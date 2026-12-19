---
title: "Weather Variables"
nav_title: "Weather Variables"
description: "Read the current weather, what comes next and how long until it changes."
order: 10
---

These variables work in any [number expression](https://0vergrown.github.io/Handbook/docs/datapack/data-types/expression), and in [string expressions](/features/string_expressions).

| Variable | Gives |
| --- | --- |
| `weather_now` | The current weather: `0` clear, `1` rain, `2` thunderstorm. |
| `weather_next` | The weather that comes next, with the same numbers. |
| `weather_time_left` | Ticks until the weather changes. |
| `weather_clear_time` | Ticks left of clear weather set by `/weather clear`. Otherwise `0`. |
| `weather_rain_time` | Ticks until rain starts, or stops if it is raining. |
| `weather_thunder_time` | Ticks until thunder starts, or stops if it is on. Thunder can be on without rain, and then it does not show. |

There are 20 ticks in a second.

Every dimension reads the overworld's weather. Changing the weather, with `/weather` or by sleeping, changes the forecast.

While the `doWeatherCycle` gamerule is off, `weather_time_left` is `0` and `weather_next` is the current weather.

> [!NOTE]
> Only the server knows these. They are `0` in anything the player's own game works out, such as item tooltips and power names.

## Example

```json
{
    "type": "apoli:text",
    "text": "${if(weather_next == 0, 'Clear skies', if(weather_next == 1, 'Rain', 'A thunderstorm'))} in ${format(weather_time_left / 1200, 1)} minutes"
}
```

Shows a forecast above the hotbar, such as "Rain in 4.5 minutes".
