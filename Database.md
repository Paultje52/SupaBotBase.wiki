When enabling the database, you can get, set or delete keys. It's set on `bot.database`, in commands/events/functions on `this.main.database`.

## Get
```js
let result = database.get("key");
```

## Set
```js
database.set("key", "value");
```

## Delete
```js
database.delete("key");
```

## Key names
User data: `user-<ID>`, on a message on `message.author.settings`.<br>
Guild data: `guild-<ID>`, on a message on `message.guild.settings`.<br>
Errors: `error-<ID>`<br>
The table used is `SupaBotBaseData`. This can't be changed without changing the source code!

## Sqlite database
Access the database itself on the property `db`.
```js
database.db.prepare("SELECT key FROM `SupaBotBaseData` WHERE `key` LIKE 'error-________'").get();
```