---
title: "String Expressions"
nav_title: "String Expressions"
description: "Put ${...} in text to fill in names, stored strings, numbers and more."
order: 8
---

A string expression fills in part of a text when it is used. Write it as `${...}` inside the text:

```json
"command": "say Hello ${name}, you have ${mana} mana"
```

A field that holds only an expression can also be written as an object:

```json
"value": { "expression": "upper(name)" }
```

Both forms take the same expressions. Use `\\${` in JSON for a plain `${` that is not filled in.

If an expression has a mistake, such as an unknown variable, the text is shown as it is and a warning names it in the game log.

## Where it works

Text players see:

- `apoli:text` and `apoli:print` actions.
- `apoli:radial_menu` entry tooltips.
- `apoli:modify_label_render` labels.
- `apoli:tooltip` item tooltips.
- Power `name` and `description`, in the origin screen and the skill tree.
- Origin `name` and `description`, and layer `name`, in the Origins screens.
- Badge tooltips (`origins:tooltip` and `origins:keybind` text) in the origin screen.
- `apoli:gui` titles, texts, tooltips, text box `start_text` and `hint`. GUI texts update while the GUI is open.
- Screen titles of `apoli:inventory`, `apoli:furnace`, `apoli:brewing_stand` and the `apoli:open_station` action.
- `message` of `apoli:prevent_sleep`, `apoli:prevent_spawn_point` and Spell Engine's `prevent_spell_cast`.
- Keybind names.

Commands and selectors:

- `apoli:execute_command` (entity, bi-entity and block). `${...}` is filled in before Apoli's own `%a`, `%t` and `$(...)`.
- `command_at_hit` and `command_along_ray` of `apoli:raycast`.
- `command` of the `apoli:command` entity and block conditions.
- `selector` of `apoli:selector_action`, `apoli:modify_camera` and `apoli:gui` entity views. A GUI view's selector is filled in when the GUI opens.

Names and ids:

- [`aea:string_resource`](/powers/string_resource), [`aea:set_string_resource`](/actions/set_string_resource) and the [`aea:string`](/conditions/string) condition.
- `objective` and `name` of the `apoli:scoreboard` condition.
- `id` of `apoli:save_location`, `apoli:teleport_to_location` and the `apoli:has_location` condition, for a waypoint per player or per name.
- `player_name` of `apoli:disguise_as`.
- `command_tags` of the `apoli:has_command_tag` condition.
- `text` of the `apoli:text_box` condition.
- `criteria` and `criterion` of `apoli:advancement`.
- `name` of the `apoli:name` damage condition.
- `arguments` of `apoli:run_function`. See below.

Most places fill in text for the entity that runs the action or has the power. A damage condition uses the entity being hurt. Power, origin and layer names, keybind names and item tooltips are filled in on the viewing player's game for that player, so `nbt(...)` and `storage(...)` are empty there.

### Function arguments

An `apoli:run_function` argument that holds `${...}` is filled in each time the function runs, so any field of any action inside an `apoli:function` can take a value built from text. No extra field is needed. An argument that is one `${...}` giving a number, such as `"${mana * 2}"`, is passed as a number. Anything else is passed as text. This works with `use_expressions` too: arguments with `${...}` are filled in as text, and the others are still read as number expressions.

```json
{
    "type": "apoli:run_function",
    "function": "example:announce",
    "arguments": {
        "who": "${upper(name)}",
        "amount": "${example:mana / 10}"
    }
}
```

## Values

| Write | Gives |
| --- | --- |
| `'text'` or `"text"` | That text. Single quotes avoid escaping in JSON. |
| `12`, `mana * 2`, `health > 5` | A number, using Apoli's number expressions. |
| `example:nickname` | A [string resource](/powers/string_resource). If the id is not a string resource, it is read as a number, such as an `apoli:resource`. |
| `a + b` | Joins text. Two numbers are added. |
| `==`, `!=`, `<`, `<=`, `>`, `>=` | Compares. Text compares as text with `==` and `!=`. Gives `1` or `0`. |
| `&&`, `\|\|` | And, or. Empty text and `0` count as false. |
| `( ... )` | Groups. |

### Variables

| Variable | Gives |
| --- | --- |
| `name` | The entity's name. |
| `display_name` | The name with team colours and labels. |
| `uuid` | The UUID. |
| `type` | The entity type, such as `minecraft:player`. |
| `dimension` | The dimension, such as `minecraft:overworld`. |
| `biome` | The biome the entity stands in. |
| `powers` | The entity's powers, as ids joined by `, `. Sub powers of `apoli:multiple` powers are left out. |
| `all_powers` | Like `powers`, with sub powers too. |
| `power_names` | The names of the entity's powers, joined by `, `, in each player's own language. Sub powers, `hidden` powers and powers with no name (no `name` and no translation) are left out. |
| `mainhand_item`, `offhand_item` | The held item's id, such as `minecraft:diamond_sword`. Empty when the hand is empty. |
| `mainhand_name`, `offhand_name` | The held item's name, including names from an anvil. |
| `message` | The chat message, inside `apoli:action_on_sending_message`. Empty elsewhere. |

In a bi-entity action, add `actor_` or `target_` in front of a variable or resource for that entity: `${target_name}`, `${actor_example:nickname}`.

With Origins installed, `origin('origins:origin')` gives the entity's origin id in that layer and `origin_name('origins:origin')` gives its name, with any `${...}` in the name filled in for the entity.

`screen_power_names` is made for badges and descriptions in the origin screen. While the screen is open it gives the names of the powers of the origin on screen, in the origin's order, so the list is right before the player picks it. Anywhere else it is the same as `power_names`.

### Functions

Positions count from 0. A negative position counts from the end.

| Function | Gives |
| --- | --- |
| `upper(s)`, `lower(s)`, `trim(s)`, `reverse(s)` | The text changed. |
| `length(s)` | The number of characters. |
| `substring(s, start, end)` | Part of the text. `end` is optional. |
| `break(s, n, separator)` | The `n`th item of a list, with spaces around it trimmed. `separator` is optional and defaults to `,`. `break(powers, 3)` is the third power and `-1` is the last item. Out of range gives empty text. |
| `replace(s, regex, with)` | Every match of a [regex](https://regexr.com) replaced. `$1` in `with` is a group. |
| `replace_text(s, find, with)` | Every copy of `find` replaced, with no regex. |
| `filter(s, regex)` | Only the parts that match, joined. `filter(name, '[a-z]')` keeps lower-case letters. |
| `find(s, regex, group)` | The first match, or a group of it. `group` is optional. |
| `matches(s, regex)` | `1` if the whole text matches. |
| `count(s, regex)` | How many matches there are. |
| `contains(s, part)`, `starts_with(s, part)`, `ends_with(s, part)`, `equals(a, b)` | `1` or `0`. |
| `index_of(s, part)` | Where `part` first appears, or `-1`. |
| `char(n, ...)` | The characters with these codes. `char(72, 105)` is `Hi`. |
| `code(s, i)` | The code of the character at `i`. `i` is optional. |
| `number(s)` | The text read as a number, or `0`. |
| `str(n)` | A number as text. |
| `format(n, decimals)` | A number with a set number of decimals. |
| `pad_left(s, width, with)`, `pad_right(s, width, with)` | The text filled out to `width`. `with` is a space unless given. |
| `repeat(s, times)` | The text repeated. |
| `quote(s)` | The text escaped to sit inside JSON quotes, for `tellraw` and the like. |
| `if(test, a, b)` | `a` if `test` is true, otherwise `b`. |
| `translate(key, args...)` | A translation. It stays a translation until a player sees it, so each player reads it in their own language. |
| `nbt(path)` | A value from the entity's data, by [NBT path](https://minecraft.wiki/w/NBT_path_format), such as `nbt('SelectedItemSlot')`. |
| `storage(id, path)` | A value from command storage, such as `storage('example:data', 'title')`. |
| `gui_text(gui, box)` | What the player typed in a GUI text box. `gui` is the GUI power's id and `box` is the text box's id. |

Text is capped at 21845 characters.

## In number expressions

Number fields can read text with these, in Apoli's `name[...]` form: `str_length[...]`, `str_number[...]`, `char_code[...]`, `str_index[...]`, `str_count[...]`, `str_matches[...]`, `str_contains[...]` and `str_equals[...]`. They take the same arguments as the functions above.

```json
"value": "str_length[example:nickname] * 2"
```

## Examples

```json
{
    "type": "apoli:execute_command",
    "command": "tellraw @a {\"text\":\"${quote(name)} is now ${quote(example:nickname)}\"}"
}
```

Tells everyone the player's new nickname. `quote` keeps names with quotes from breaking the command.

```json
{
    "type": "apoli:simple",
    "name": "${example:nickname}'s Blessing",
    "description": "Holding ${mainhand_name}."
}
```

A power whose name follows the player's nickname, and whose description shows what they hold.
