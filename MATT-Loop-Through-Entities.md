# Loop Through Entities

Loops the `current action collection` through a set of actions one at a time; this is useful if you need to have a different random outcome for each one.

## Name

The landing of the [[Landing|MATT-Landing]] to have the loop start at. Spaces, symbols, and capitalization all must match.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

* ``{{token.name}}`` jumps to a landing matching the name of the current token.
* `{{{value.text.[0]}}` this can be used with this action following a [[Roll Table|MATT-Roll Table]] action to jump to a landing whose name matches the text result of that table; see the sample tile [[Randomized Actions|ST-Randomized Actions]].
* `{{value.totalPlayers}}` this can be used to go a [[Landing|MATT-Landing]] based on the number of players, see the sample tile [[Reference Player Count|ST-Reference Player Count]].
* `{{variable.valuename}}` can be used to jump to a [[Landing|MATT-Landing]] matching a stored [[Variable|MATT-Variable]] in the tile.

## Resume After Limit

An optional [[Landing|MATT-Landing]]; this thread will run after the loop threads are completed, Spaces, symbols, and capitalization must match.

## Notes

# Sample Tiles That Use This Action

* [[Split the Party Trap\|ST-Split the Party Trap]]

# Page Last Updated
MATT 10.20