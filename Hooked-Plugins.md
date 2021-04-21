# Hooked Plugins
EasyChannels hooks into a number of plugins to provide plenty of useful features.

## [Vault](https://github.com/MilkBowl/Vault)
Vault provides a central location to fetch data such as prefixes and suffixes. EasyChannels requires Vault to run.

## [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI)
PlaceholderAPI adds a number of customisable placeholders from other plugins. EasyChannels uses PlaceholderAPI to allow greater flexibility with chat formats.

## [DiscordSRV](https://github.com/DiscordSRV/DiscordSRV)
DiscordSRV is by far the best Discord to Minecraft bridge out there. EasyChannels integrates with DiscordSRV to allow you to link your channels to Discord channels.
### Linking Channels to DiscordSRV
To link your channels to DiscordSRV, follow these steps:
- Install and configure DiscordSRV, following the instructions set out on [their wiki](https://github.com/DiscordSRV/DiscordSRV/wiki).
- EasyChannels does not alter anything to do with the bridge between the main server chat and the `global` channel, so set that up as normal.
- Add the **in-game channel name**, along with the channel ID you want to link, to the `Channels` config option.
- Run `/discord reload` and test to see if it works.