# Handlebar Expressions

Handlebar expressions can be used to display or normalize data in actions.

You may need to include `[0]` if there is an array, such as more than one current token or more than one roll table result.

If your result includes special characters, use triple handlebars on each side: `{{{value.text.[0]}}}`.

* ``{{actor.name}}`` The name of the associated actor of the current token.
* ``{{method}}`` How the tile was triggered.
* ``{{scene.name}}`` The name of the scene the triggered tile is on.
* ``{{token.name}}`` The name of the `current token`.
* ``{{user.name}}`` The name of the triggering user.
* ``{{value.darkness}}`` The scene's darkness level.
* ``{{value.items.[0].name}}`` If used following an [[Add Item|MATT-Add Item]] action, it will use the item name.
* ``{{value.round}}`` The combat round value when triggered by the Combat Round trigger.
* ``{{{value.text.[0]}}}`` If used following a [[Roll Table|MATT-Roll Table]] action, it will use the result if it was a text entry; see the [[Random NPC Dialog|ST-Random-NPC-Dialog]] sample tile.
* ``{{value.tokens.0.id}}`` ID of the first token in the `current token collection`.
* ``{{value.time}}`` The world clock's time in minutes after midnight.
* ~~``{{value.turn}}`` The combat turn value when triggered by the Combat Turn Start trigger.~~
* ``{{variable.valuename}}`` References a stored [[variable|MATT-Variable]].

## Using Handlebar Expressions

These are just examples; all actions with value or text fields accept handlebar expressions now.

* [[Alter|MATT-Alter]] can alter an attribute by referencing a variable value; or alter a string to match a different expression.
* [[Chat Message|MATT-Chat Message]] can display any of these in the chat message.
* [[Jump to Landing|MATT-Jump to Landing]] can jump to a landing whose name matches the result of the expression.
* [[Send Notification|MATT-Send Notification]] can display any of these in the notification.

# Page Last Updated

* MATT 11.17