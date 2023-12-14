# Do You Want to Build a Campfire?

This page will walkthrough various levels of building a campfire, starting at extremely basic, and going well past what's actually needed.

## Beginner

These first few steps are basic options you can use to configure your tile.

### Base Campfire

[[https://github.com/ironmonk88/monks-module-wiki/blob/c73958dfcd0e9244607c43cc94f19592d336b8d2/MATT/Build_a_Campfire/Campfire_01.gif]]

1. On the Setup tab, remove any exiting trigger and add the `Double-Click` trigger.
2. Add your images to the `Images` tab. In my example here, the first image is the unlit one, while the second image is the lit one.
3. Add a [[Switch Tile Image|MATT-Switch Tile Image]], targeting the tile itself. For now, you can leave the `Change to` field on `next`.
4. Add an [[Activate/Deactivate|MATT-Activate Deactivate]] action; this example [[Uses Tagger|MATT-Use Tagger]] to target a light that has the matching tag `Light` on it. Change the `State` dropdown to `Toggle` for now.

Now the tile image should be synced up with the light and your campfire has a basic on/off button.

### Distance Filter

[[https://github.com/ironmonk88/monks-module-wiki/blob/c73958dfcd0e9244607c43cc94f19592d336b8d2/MATT/Build_a_Campfire/Campfire_02.gif]]

What if you don't want your players controlling the campfire from all the way across the map? Then add a [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]].

1. Add the [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]]; while you can use `Current Token` at this stage, it should be targeting the `Triggering Token` to future proof this action, and just to make it a habit. Leave the other settings of this filter on the defaults for now.

### Add a "Not Close Enough" Branch

[[https://github.com/ironmonk88/monks-module-wiki/blob/c73958dfcd0e9244607c43cc94f19592d336b8d2/MATT/Build_a_Campfire/Campfire_03.gif]]

Now we're going to branch the action flow; if there isn't a triggering token close enough to the tile, it will instead send that player a notification.

1. Change your [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]]'s `Continue If` dropdown to `Always Continue`.
2. Add a [[Check Entity Count|MATT-Check Entity Count]] into the action list after the distance filter; it needs to be `Current Tokens` here, to tell the action flow to see if a `Current Token` exists that made it through the previous filter.
   - The count field should stay at `> 0`.
   - The `Go To` field should be the name of a [[Landing|MATT-Landing]] that the action list will go to if the count isn't found. Capitalization and symbols matter.
3. Add a [[Landing|MATT-Landing]] at the end of the action thread.
   - Check the `Stop When Reached in Code` box on the landing; this makes the landing create an entirely new action thread, instead of being an extension of the original one above it.
4. Add a [[Send Notification|MATT-Send Notification]] in the new action thread created by this landing.

### Add a GM Auto-Landing

[[https://github.com/ironmonk88/monks-module-wiki/blob/c73958dfcd0e9244607c43cc94f19592d336b8d2/MATT/Build_a_Campfire/Campfire_04.gif]]

For the final beginner step, we're going to add an [[Auto-Landing|MATT-Landing#automatic-landings]] that allows the Gamemaster to skip the distance filter so that they can toggle the fire even without controlling a token nearby.

1. Add another [[Landing|MATT-Landing]] below the [[Check Entity Count|MATT-Check Entity Count]].
   - Name it `_gm`; this auto-landing will cause any Gamemaster level users to automatically start in the action list at this point and skip the distance filter.
   - Leave `Stop When Reached in Code` unchecked this time; this will allow the action thread to continue from above.