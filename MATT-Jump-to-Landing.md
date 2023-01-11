# Jump to Landing

When this action is reached in the action list, it jumps to a [[Landing|MATT-Landing]] with a name matching the one entered here.

## Name

The landing of the [[Landing|MATT-Landing]] to redirect to. Spaces, symbols, and capitalization all must match.

### Handlebar Expressions

This action accepts ``{{value.text.[0]}}``; this can be used with this action following a [[Roll Table|MATT-Roll Table]] action to jump to a landing whose name matches the text result of that table.

[[https://github.com/ironmonk88/monks-module-wiki/blob/6b5d1360c1af754300caa649f84e2505b0090df4/MATT/Logic/Jump_to_Landing/Jump_to_Landing_from_Roll_Table.png]]

## Limit

Limits the jump to the landing to ``X`` loops, then continues down the action list after that amount is reached.

## Notes

* **Warning**: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.

## Page Last Updated
MATT 10.10