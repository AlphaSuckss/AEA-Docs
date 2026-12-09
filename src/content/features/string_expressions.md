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

- [`aea:string_resource`](/powers/string_resource), [`aea:set_string_resource`](/actions/set_string_resource) and the [`aea:string`](/conditions/string) condition.
- `apoli:execute_command` (entity, bi-entity and block). `${...}` is filled in before Apoli's own `%a`, `%t` and `$(...)`.
- `apoli:text` and `apoli:print` actions.
- `apoli:radial_menu` entry tooltips.
- `apoli:modify_label_render` labels.
- `apoli:tooltip` item tooltips.
- Power `name` and `description`, in the origin screen and the skill tree.
- `apoli:gui` titles, texts, tooltips and text box `start_text`. GUI texts update while the GUI is open.

Most places fill in text for the entity that runs the action or has the power. A power's name and description, and item tooltips, are filled in on the viewing player's game for that player, so `nbt(...)` and `storage(...)` are empty there.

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
| `powers` | Every power the entity has, as ids joined by `, `. |
| `mainhand_item`, `offhand_item` | The held item's id, such as `minecraft:diamond_sword`. Empty when the hand is empty. |
| `mainhand_name`, `offhand_name` | The held item's name, including names from an anvil. |
| `message` | The chat message, inside `apoli:action_on_sending_message`. Empty elsewhere. |

In a bi-entity action, add `actor_` or `target_` in front of a variable or resource for that entity: `${target_name}`, `${actor_example:nickname}`.

With Origins installed, `origin('origins:origin')` gives the entity's origin id in that layer and `origin_name('origins:origin')` gives its name.

### Functions

Positions count from 0. A negative position counts from the end.

| Function | Gives |
| --- | --- |
| `upper(s)`, `lower(s)`, `trim(s)`, `reverse(s)` | The text changed. |
| `length(s)` | The number of characters. |
| `substring(s, start, end)` | Part of the text. `end` is optional. |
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
