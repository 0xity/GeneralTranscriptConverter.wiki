This wiki documents the functions available when using GTC as a module.

**load_charts()** — Loads all the json files in the notation_systems directory. Returns a list/array of all files as dictionaries.

**dict_find_key_by_value(system, value)** — Returns the *first* instance of `value` in a dictionary.

**find_system_by_name(systems, name)** — Returns the *first* system it finds that contains `value` in its `"name"` array if `name` is a valid string in said array. Otherwise returns `None`

**input_valid_system(systems, prompt)** — Prompts the user to write the name of a notation system.
- if the input is a word from quit_words ("exit", "quit", "close"), it returns the string `"exit"`.
- if the input isn't a valid name in any system, it returns the string `"invalid"`.
- otherwise returns the output of `find_system_by_name(systems, name)`.

**find_instances_in_system(system, symbol)** — Returns a list of all symbols in `system` that start with `symbol`.

**handle_invalid_value(symbol)** — Asks the user for input.
- if input is `"1"`, it returns `"remove"`.
- if input is `"2"`, it returns `"change"`.