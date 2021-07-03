# Commands

## `/channels`
Returns a list of all channels that the user has access to.

Permission: `easychannels.listchannels` (Set to true by default)

Aliases: `/channellist`, `/chlist`, `/listchannels`

## `/leavechannel <channel>`
Stop listening to messages coming from a particular channel.

Permission: `easychannels.leavechannel` (Set to true by default)

Aliases: `/leave`, `/stoplistening`, `/mutechannel`

## `/listenchannel <channel>`
Start listening to a specific channel without joining it

Permission: `easychannels.listenchannel` (Set to true by default)

Aliases: `listen`, `startlistening`, `unmutechannel`

## `/globalchat [message]`
Send a quick message to the global channel, or return to automatically speaking there if a message is not specified.

Aliases: `/g`

## `/<channelcommand> [message]`
Send a quick message to a particular channel, or start automatically speaking in that channel if no message is specified.

## `/easychannels reloadconfig`
Reload the plugin's configuration (anything to do with channels cannot be reloaded and requires a restart to take effect)

Permission: `easychannels.reloadconfig`