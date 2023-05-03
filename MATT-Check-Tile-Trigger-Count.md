# Check Tile Trigger Count

A more advanced version of the `Min. Required to Trigger` field; it allows actions to continue, branch, or stop if the trigger count isn't met.

## Trigger Count

* `< > =` Are all operators that can be used to fine tune your tile trigger.
  * `≤ ≥` Do not work.
* You **need** a space between your operators and the value.
* `{{value.text.[0]}}` can be used with this action following a [[Roll Table|MATT-Roll Table]] action, then continues depending on the result.
* `% 2 == 0` can be used to branch the action thread based on whether its an odd or even numbered trigger count. See [[Alternating Triggers|ST-Alternating Triggers]].

## Unique Token Triggers

Check this to have it count how many times it was triggered by unique tokens instead of all triggers.

## If No Success Go To

Enter the name of a [[Landing|MATT-Landing]] within the same tile that's jumped to if the desired count isn't met.

## Notes

* This action requires `Tile History` to be active.

# Sample Tiles That Use This Action

* [[Alternating Triggers\|ST-Alternating Triggers]]
* [[Clock\|ST-Clock]]

# Page Last Updated

MATT 10.12