## Defaults

Below you will find the default configuration file v3 for the plugin version 2.2.

```YAML
# You will find all available translations inside the lang folder.
#
# To use custom translations just make a new file called "lang_<code>_<country>_custom.properties", replace <code> with your
# language code (i.e. en) and <country> with your country code (i.e. US) and then replace the below code (i.e. en_US_custom).
# The plugin will automatically use the default language files for every string that isn't customized by you.
# Expected type: string, default: en_UK
language: en_UK

# If you want the messages to be shown depending on the player selected locale. Custom translations will be used, if done correctly.
# Expected type: boolean, default: false
usePlayerLocale: false

# Per default the plugin handles the highest roll-able number as a critical success. If you want to change this behaviour, you may do this here.
# Expected type: boolean, default: false
useLowestNumberForCriticalSuccess: false

# The range where other players around the one who rolls the dice will be getting his results. If changed to 0 the announcement ist global.
# Expected type: int, default: 15
rangeForResultAnnouncement: 15

# Uses the chat range of the VentureChat channel instead of the rangeForResultAnnouncement value.
# Expected type: boolean, default: false
useVentureChatChannelRange: false

# Not meant for production use. Enable if you need help finding configuration errors or in correspondence with the developer.
# Expected type: boolean, default: false
enableDebugMessages: false
```

## Applying Changes

After you edited the configuration to your liking you may load those changes by executing `/vdice reload` either inside the console or from in-game.

## Custom Translations

As the first comment inside the default configuration tells you, you have the possibility to customize nearly any text displayed inside the plugin. For that you create a new `.properties`-file inside the plugins `lang`-folder. You can either create a translation by creating a `lang_<language>_<country>.properties`-file (e.g. `lang_fr_FR.properties`) translating all strings inside the default `lang.properties`-file, or you can customize an already existing language by creating a `lang_<existing-language>_<existing-country>_custom.properties`-file (e.g. `lang_de_DE_custom.properties`). There you can copy specific strings over from the corresponding language file and customize them to your likings.

VestriaDice has full support for the [MiniMessage Syntax](https://docs.adventure.kyori.net/minimessage.html) so make sure to use it well!

## Debugging

If something goes wrong you can always enable debug messaging at the bottom of the configuration. It will show you a few more messages inside the console helping you to pin down the error. It may be possible that I will request you to turn the debug messaging on before I ask you for your logs inside a GitHub issue.