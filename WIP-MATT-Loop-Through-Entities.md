# Loop Through Entities


## Name

The landing of the [[Landing|MATT-Landing]] to redirect to. Spaces, symbols, and capitalization all must match.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

* ``{{token.name}}`` jumps to a landing matching the name of the current token.
* `{{{value.text.[0]}}` this can be used with this action following a [[Roll Table|MATT-Roll Table]] action to jump to a landing whose name matches the text result of that table; see the sample tile [[Randomized Actions|ST-Randomized Actions]].
* `{{value.totalPlayers}}` this can be used to go a [[Landing|MATT-Landing]] based on the number of players, see the sample tile [[Reference Player Count|ST-Reference Player Count]].
* `{{variable.valuename}}` can be used to jump to a [[Landing|MATT-Landing]] matching a stored [[Variable|MATT-Variable]] in the tile.

## Resume After Limit

Limits the jump to the landing to ``X`` loops, then continues down the action list after that amount is reached.

## Notes


# Sample Tiles That Use This Action



# Page Last Updated
MATT 10.20