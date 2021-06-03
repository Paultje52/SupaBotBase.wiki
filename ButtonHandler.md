> **NOTE:** This code isn't available yet in the public release, only in the beta.

You can also send buttons in your messages via SupaBotBase and do something when they get clicked. The sending, including the different restriction options, is done via the [ButtonHandler](#ButtonHandler). Creating the buttons is done via the [Button](#Button) and [ButtonRow](#ButtonRow) classes. Aside from that, you can also find [colors](#colors) in the export.
```js
const { ButtonHandler,
  ButtonHandler: { Button, ButtonRow, colors: buttonColors }
} = require("supabotbase");
```

# ButtonHandler
With the button handler, you can setup the message, add button rows containing buttons and restricting the use to one user. This class is chainable.
## Constructor
The constructor has one parameter, SupaBotBase. In commands, events and functions it's found on `this.main`.
```js
new ButtonHandler(this.main)
```

## setRows
With this method, you can set the rows for the buttons. When adding buttons to a message, you have to add the buttons in rows and the rows in the message. Each new parameter is a new row. For more information about the rows, look at the [ButtonRow](#ButtonRow) class.
```js
new ButtonHandler(this.main)
  .setRows(...rows)
```

## restrictTo
With this method, you can restrict the use of the buttons in a message to one user. The parameter needs to be a discord.js user, for example `message.author`.
```js
new ButtonHandler(this.main)
  // ...
  .restrictTo(message.author)
```

## setMessage
You can set the content of the message with this method. You have to specify the content or the embed. The parameter is just a string.
```js
new ButtonHandler(this.main)
  // ...
  .setMessage("Test!")
```

## setEmbed
You can set the embed of the method with this method. The parameter is a discord.js RichEmbed.
```js
new ButtonHandler(this.main)
  // ...
  .setEmbed(new Discord.RichEmbed()
    .setDescription("Test!")
  )
```

## send
The last method, `send`, is for sending the message. It requires a Discord.js message. When using this in a command, the ButtonHandler will automatically detect if it's a slash command and send the message the proper way.
```js
new ButtonHandler(this.main)
  // ...
  .send(message).then(() => {
    // Message is sent!
  });
```

## Events
Aside from the main methods, the ButtonHandler class extends the EventEmitter class from Node.JS. Because of this, you can add listeners for the event `click` to capture clicks and doing something with that.

The click event gives two parameters: The ID (From the button) and an object with two possible actions: `update` or `delete`.
```js
new ButtonHandler(this.main)
  // ...
  .send(message).then((handler) => {
  
    handler.on("click", (buttonId, { update, delete }) => {
      // Do something with the click!
    });

  });
```

With update, you can update the message. Before calling `update`, you can change the embed by calling [`ButtonHandler#setEmbed`](#setEmbed) or [`ButtonHandler#setMessage`](#setMessage). 
```js
handler.on("click", (buttonId, { update: updateMessage }) => {
  handler.setContent(`Last button click: **${buttonId}**`);
  updateMessage();
});
```

If you want to delete the message, you can call the `delete` function.
```js
handler.on("click", (buttonId, { delete: deleteMessage }) => {
  if (buttonId === "delete") deleteMessage();
});
```