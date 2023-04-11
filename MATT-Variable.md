# Variables

The [[Set Value|MATT-Set Value]] action allows you to store information in the tile, such as attribute values from the triggering token, and then reference them later in the action list, or even apply them to the next token to trigger the tile.

The [[Alter|MATT-Alter]] action can set attributes to stored variables using the handlebar expression ``{{variable.valuename}}``, replacing `valuename` with the name entered.

Variables are all currently being stored as strings; MATT 10.13 is probably changing this so that things that can be stored in values will be. 