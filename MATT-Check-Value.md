# Check Value

Checks to see if a value was met while triggering, such as checking whether a key was pressed while the tile was triggered by one of the click based triggers.

## Value Name

There are various types of values being passed. First code block is the value name, subsequent code blocks are accepted values.

### Keys

The name of the key you want to require being held down while clicked; it accepts the following keys:

* `event.shiftKey`, boolean (`true` or `false`)
* `event.ctrlKey`, boolean (`true` or `false`)
* `event.altKey`, boolean (`true` or `false`)

### Direction

The direction the triggering token was moving.

* `direction.x`, `= "left"` or `= "right"`
* `direction.y`, `= "up"` or `= "down"`

### Misc

* `darkness`, `< > =` operators and a range of `0` to `1` in 0.01 increments. 
* `time`, `< > =` operators, and a value of minutes after midnight.

## Value

This is going to depend on the value you're using; see above.

## Go To Landing on Fail

Optional: Enter the exact name of a [[Landing|MATT-Landing]] that will be jumped to if the desired count isn't met. If left blank, the action thread will instead stop if the count isn't met.

## Notes

* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.
* The key values default to `true` when triggering the tile via the right-click context menu.

# Sample Tiles That Use This Action
* [[Darkness Activated Tile\|ST-Darkness Activated Tile]]

# Page Last Updated
* Foundry 13.351
* MATT 13.06