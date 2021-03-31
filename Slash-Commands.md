SupaBotBase has support for discord's slash command. You can read the Discord slash commands documentation [here](https://discord.com/developers/docs/interactions/slash-commands). SupaBotBase automatically handles slash command calls, parses the args, creates an internal message object and calls the command.

## Command settings
There are two command settings for slash commands, [setSlashCommandsEnabled()](./Commands#thissetslashcommandsenabled) and [setSlashCommandType()](./Commands#thissetslashcommandtype). Click on these functions for more information.

## Args
You can also add arguments to commands. This is a bit complicated, but it's explained very well in the [discord documentation](https://discord.com/developers/docs/interactions/slash-commands#example-walkthrough). There are just two differences.
1. You can set a normal javascript object, no need for json.
2. What you put in the `setArgs()` function, is the objects you put into `options` in the Discord documentation. Don't use an array, just use each option as a new argument. 

When setting a sub-command, you can just put `options` in that object. For the value of options, put an array with the arguments for that sub-command in there.

## Guild support
Currently, SupaBaseBot only supports global slash commands and the same commands in one guild for testing.

## Enabling slash commands
It's recommended to enable slash commands after your bot is logged in. The `bot.start()` method is asynchronous. Await it and then call `bot.registerSlashCommands()` method. When in development, set the argument as your development guild id, so the slash commands are applied immediately. 

## Removing all the slash commands
You can remove all the slash commands using `bot.removeSlashCommands()`. Just like registering slash commands, you can set the guildID so it removes the slash commands within that guild.

## Limitations
There are a couple limitations while using slash commands. When receiving a slash command, you have up to 15 minutes to respond. You can respond with `message.answerCommand()`. After that, you can edit the message with `.edit` and remove it with `.delete`. Setting a timeout works just like discord.js' `message#delete`: `{timeout: 1000}` for a timeout of one second.

When the slash command is hidden, you can't send embeds. When it's show you can.