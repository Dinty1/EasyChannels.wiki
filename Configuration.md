# Configuring the plugin
There are a number of options that can be changed with the plugin. These options are explained below.
You **MUST** restart your server after changing any channel-related configuration options. For anything else, you can use /easychannels reloadconfig

## `config-version`
An internal option used to track whether the configuration needs to be updated. Please leave this alone.

## `notify-admins-of-updates` (true/false)
Whether players with the easychannels.adminalerts permission should be notified of available updates when they log in.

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

## Messages
Messages that are sent to the player when they do something. To disable a message, set the relevant config option to `""`.
- `channel-set-message` - shown when a player has started autochatting in a channel
- `channel-left-message` - shown when a player has stopped listening to a channel
- `now-listening-message` - shown when a player has started listening to a channel

## `channels`
This option consists of a list of channel configurations. An example is pasted below.
```yaml
  - name: staff
    commands: [s, staffchat, sc]
    permission: staffchannel
    format: "&5[Staff] &7%username%: &r%message%"
    discord-format: "&5&o[Staff] &7%name%: &r%message%"
```
### Options
- `name` - The name of the channel, can be any value except "global".
- `commands` - A list of commands that can be used to access the channel.
- `permission` (Optional) - The permission required to access the channel, is prefixed with `easychannels.`. For example, if you set `permission` to `staffchannel` then it will become `easychannels.staffchannel`.
- `format` - The format given to messages in-game. Available placeholders are as follows:

  - `%username%` - The player's username.
  - `%displayname%` - The player's displayname.
  - `%message%` - The message.
  - `%prefix%` - The player's prefix.
  - `%suffix%` - The player's suffix.
  - Any PAPI placeholders.

- `discord-format` (Optional) - The format given to messages coming from Discord, if DiscordSRV is installed and the channel is linked to a Discord channel. Available placeholders:

  - `%name%` - The user's displayname.
  - `%username%` - The user's Discord username.
  - `%tag%` - The user's Discord tag.
  - `%message%` - The message.
  - Any non-player PAPI placeholders.

- `range` (Optional) - The distance to broadcast messages (only players within this distance will receive them). Keep in mind that if you are linking this channel to Discord, you may see some unexpected behaviour. Set to a number less than 1 or remove entirely to disable.