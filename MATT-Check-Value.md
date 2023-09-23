# Check Value

Checks to see if a particular key was pressed while the tile was triggered by a click trigger, then continues, stops, or redirects based on the result.

## Value Name

The name of the key you want to require being held down while clicked; it accepts the following keys:

* `event.shiftKey`
* `event.ctrlKey`
* `event.altKey`

## Value

This is going to depend on the value you're using; for the three key-press ones above, use `true`.

## Go To Landing on Fail

Enter the exact name of a [[Landing|MATT-Landing]] that can jumped to if the desired key wasn't pressed.

# Page Last Updated
MATT 11.07