[[https://github.com/ironmonk88/monks-module-wiki/blob/bacb6572a0edc508b7286789b859d7b06f495a96/MATT/Actions/Stop_Token_Movement/Stop_Token_Movement_Example.gif]]

# Stop Token Movement

Stops token movement when the tile is triggered from a token entering or exiting it.

## Snap to Grid

Turn Snap to Grid on so the token will fully enter the square.

[[https://github.com/ironmonk88/monks-module-wiki/blob/bacb6572a0edc508b7286789b859d7b06f495a96/MATT/Actions/Stop_Token_Movement/Stop_Token_Movement_Comparison.png]]

## Notes

* Due to the way Foundry handles movement, this action takes effect no matter where in the action list it is placed. Otherwise, by the time it would reach this action in the action list, the token will have likely moved past the intended stop point. See [[Move|MATT-Move#original-destination]]'s `Original Destination` section for a workaround.
* This action only works with `Enter` and `Exit` trigger methods, not `On Movement`; otherwise the token would never be able to move.
* If you need to continue to lock their movement once this has been triggered, use Tokenbar's [[Change Movement Mode|MATT-Change-Movement-Mode]].

## Page Last Updated
MATT 10.10