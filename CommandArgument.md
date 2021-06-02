> **NOTE:** This code isn't available yet in the public release, only in the beta.

> The CommandArgument class is more than just a class. It also exports `CommandArgumentChoice` and `types`.

With CommandArgument you can create easily readable and debuggable arguments for your commands. You can get to it by the property `CommandArgument` on `SupaBotBase`.
```js
const { CommandArgument } = require("supabotbase");
```
The `CommandArgumentChoice` and `types` are properties of `CommandArgument`.
```js
const { 
  CommandArgument, 
  CommandArgument: {CommandArgumentChoice, types: commandArgumentType} 
} = require("supabotbase");
```

# CommandArgument
**Todo!**

# CommandArgumentChoice
When setting the argument type to a string, you can add possible options via the CommandArgumentChoice. This class is chainable.
## Constructor
Nothing special. You don't need extra arguments or something like that in the constructor.
## setName
Sets the name, the part the user can see. Needs to be a string between 2 and 100 characters.
## setValue
Sets the value, the part that your code receives. Needs to be a string between 2 and 100 characters.
## Example
```js
new CommandArgumentChoice()
  .setName("Ban the user") // What the user sees
  .setValue("ban") // what your code recieves
```

# Types
There are a couple types for command arguments. Here is a list.
* **subCommand**: You can put arguments in here.
* **subCommandGroup**: You can put subCommands in here
* **string**
* **integer**
* **boolean**
* **user**
* **channel**
* **role**