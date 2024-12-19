#

This wiki documents the functions available when using GTC as a module.

***
These methods *will* change in the future, so check the wiki before updating the script!
***
**load_charts()** — Loads all the json files in the notation_systems directory. Returns a list/array of all files as dictionaries.

**dict_find_key_by_value(system `(dict)`, value `(str)`)** — Returns the *first* instance of `value` in a dictionary.

**find_system_by_name(systems `(list)`, name `(str)`)** — Returns the *first* system it finds that contains `value` in its `"name"` array if `name` is a valid string in said array. Otherwise returns `None`

**input_valid_system(systems `(list)`, prompt `(str)`)** — Prompts the user to write the name of a notation system.
- if the input is a word from quit_words ("exit", "quit", "close"), it returns the string `"exit"`.
- if the input isn't a valid name in any system, it returns the string `"invalid"`.
- otherwise returns the output of `find_system_by_name(systems, name)`.

**find_instances_in_system(system `(dict)`, symbol `(str)`)** — Returns a list of all symbols in `system` that start with `symbol`.

**handle_invalid_value(symbol `(str)`)** — Asks the user for input.
- if input is `"1"`, return `"remove"`.
- if input is `"2"`, return `"change"`.
- if input is `"3"`, return `"assign"`.
- if input is `"4"`, return `"include"`.
- if input is `"5"`, return `"ignore"`.
- if input is an element in `quit_words`, it returns `"exit"`.
- otherwise returns nothing.

**handle_doubled(symbol `(str)`, keys `(list)`)** — Asks the user for input. Adds an option for every element in `keys`
- if input is `"0"`, return `"ignore"`
- if input is another number in a string:
  - if input is a valid option for a key in `keys`, return selected key.
  - else, return `"invalid"`
- if input is an element in `quit_words`, it returns `"exit"`.

**handle_invalid_key(key `(str)`)** — Asks the user for input.
- if input is `"1"`, return `"remove"`
- if input is `"2"`, return `"change"`
- if input is `"3"`, return `"assign"`
- if input is `"4"`, return `"note"`
- if input is an element in `quit_words`, it returns `"exit"`.
- otherwise returns "invalid"

**process_system(system `(dict)`)** — Returns a dictionary with everything except dictionaries removed from `system`, then appends for every element's key in every dictionary the key of the dictionary.
- `"modifiers": {"straight": "S"}` turns to `"modifiers/straight": "S"`

**yoink_bools(system `(dict)`)** — Returns a list of all the bools in `system`

**translate(user_input `(str)`, from_system `(dict)`, to_system `(dict)`)** — Uses almost every function from above, so expect many prompts that require user input. Automatically handles shiftstones, double values and missing keys and values. Has extra logic for `text` to remove the last `, ` of the notation. Notes need to be inserted one by one, without the note symbol.