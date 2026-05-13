# Handlebar Expressions

Handlebar expressions can be used to display or normalize data in actions.

> Wherever you place the handlebars, it will instead be treated as the actual data; IE: `{{user.name}}` will be treated as `Gamemaster` if Gamemaster triggers that tile, but will treated as `Bob` if Bob triggers it.

You may need to include `[0]` if there is an array, such as more than one current token or more than one roll table result.

If your result includes special characters, you may need to use triple handlebars on each side: `{{{value.text.[0]}}}`.

Expressions cannot be nested, e.g. `{{variable.{{actor.name}}}}` will not work.

* ``{{actor.name}}`` The name of the associated actor of the `triggering token`.
  * In some systems, you may need to use add `.system` after `actor` to reference actor attributes; `{{actor.system.name}}`.
* ``{{darkness}}`` The scene's darkness level.
* ``{{method}}`` How the tile was triggered.
* ``{{scene.name}}`` The name of the scene the triggered tile is on.
* ``{{time}}`` The world clock's time in minutes after midnight.
* ``{{token.name}}`` The name of the `triggering token`.
* ``{{user.name}}`` The name of the `triggering user`.
* ``{{value.entityType.length}}`` The number of entities of that type returned by a [[Check Entity Count|MATT-Check Entity Count]]. `entityType` will need to be replaced with the type of entity you are checking, such as `token`.
* ``{{value.items.[0].name}}`` If used following an [[Add Item|MATT-Add Item]] action, it will use the item name.
* ``{{value.round}}`` The combat round value when triggered by the Combat Round trigger.
* ``{{{value.results.[0].description}}}`` If used following a [[Roll Table|MATT-Roll Table]] action, it will use the result if it was a text entry; see the [[Random NPC Dialog|ST-Random-NPC-Dialog]] sample tile.
* ``{{value.tiles.[0].x}}`` X value of the first tile in the `current tile collection`.
* ``{{value.tokens.[0].actor.system.skills.prc.passive}}`` passive perception of the first token in the `current token collection`.
* ``{{value.tokens.[0].id}}`` ID of the first token in the `current token collection`.
* ``{{value.tokens.[0].name}}`` The name of the first token in the `current token collection`.
* ~~``{{value.turn}}`` The combat turn value when triggered by the Combat Turn Start trigger.~~
* ``{{variable.valuename}}`` References a stored [[variable|MATT-Variable]].

Handlebars can also reference an entity's attributes; ``{{actor.system.skills.prc.passive}}``, ``{{token.texture.src}}`` or ``{{tile.texture.src}}``. Depending on the use case, ``entity`` may need to be used in place of either `token` or `tile`.

## Using Handlebar Expressions

These are just examples; all actions with value or text fields accept handlebar expressions now.

* [[Alter|MATT-Alter]] can alter an attribute by referencing a variable value; or alter a string to match a different expression. The various entity links on Alter's page have information on getting attribute paths.
* [[Chat Message|MATT-Chat Message]] can display any of these in the chat message.
* [[Jump to Landing|MATT-Jump to Landing]] can jump to a landing whose name matches the result of the expression.
* [[Send Notification|MATT-Send Notification]] can display any of these in the notification.

## Notes
* $\color{yellow}{\textsf{Warning}}$: If your handlebars are referencing a datapath that gets changed due to Foundry or module updates, like the Foundry V10 update that changed `img` to `texture.src`, you will sadly have to go through and fix these manually on all your tiles. 

# Page Last Updated

* Foundry 13.347
* MATT 13.05