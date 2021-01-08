With the function `bot.setConfig`, you can set your config. You can set a couple keys in this config to configure a couple things.

## Disable
There are three options you can disable.
- Message: This disables the command triggers from normal text messages.
- Slash: This disables slash command triggers.
- MentionPrefix: This disables mention (@BOT) as a message trigger prefix.

When you want to disable something, set the key in the object `disable` as value `true`.

**Example**
```js
disable: {
  message: false, // Don't disable message command triggers
  slash: true, // Disable slash command triggers
  mentionPrefix: true // Disable Mention Prefix
}
```

## Prefix
When you don't use a database, you can set your own prefix with the `prefix` option. When you don't, the default prefix is `.`.

**Example**
```js
prefix: "!" // Sets the prefix as ! (!help etc)
```

## Database
With this option in the config, you can set default guild and user settings. There are two objects in this object.
- defaultGuildSettings
- defaultUserSettings

**DefaultUserSettings**<br>
This sets the default user settings.
> **Example**
> ```js
> database: {
>   defaultUserSettings: {
>     balance: 100
>   }
> }
> ```

**DefaultGuildSettings**<br>
This sets the default guild settings. When you set `prefix`, it's the prefix in that guild.
> **Example**
> ```js
> database: {
>   defaultUserSettings: {
>     prefix: "!"
>   }
> }
> ```

## Whole config
This is an example of the whole config.
```js
module.exports = {
  disable: {
    message: false,
    slash: false,
    mentionPrefix: false
  },
  prefix: ".",

  database: {
    defaultGuildSettings: {
      prefix: "!"
    },
    defaultUserSettings: {}
  }
};
```