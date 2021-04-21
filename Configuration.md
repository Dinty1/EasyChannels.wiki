# Configuring the plugin
There are a number of options that can be changed with the plugin. These options are explained below.

## `config-version`
An internal option used to track whether the configuration needs to be updated. Please leave this alone.

## `modify-global-chat` (true/false)
Whether to modify the global chat format (keep this disabled if you modify chat with another chat plugin).

## `global-format`
The format given to global chat messages, if `modify-global-chat` is set to true.
### Available Placeholders
- `%username%` - The player's username
- `%displayname%` - The player's displayname
- `%message%` - The message
- `%prefix%` - The player's prefix
- `%suffix%` - The player's suffix
- Any PAPI placeholders