# Stop Additional Tiles Triggering

Stops the triggering of any other tiles that have a lower priority than the tile running this action.

Trigger priority is determined by these steps, in order:

1. Distance to when they were triggered.
2. Trigger methods, in order; `elevation`, `rotation`, `movement`, `exit`, `enter`, `stop`.
3. Z-index (the `Sort` field on the Basic tab of tile configuration).

## Notes

## Page Last Updated

* Foundry 12.331
* MATT 12.02