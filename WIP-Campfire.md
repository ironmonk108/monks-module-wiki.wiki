#

This page will walkthrough various levels of building a campfire, starting at extremely basic, and going well past what's actually needed.

## Base Campfire

[[https://github.com/ironmonk88/monks-module-wiki/blob/c73958dfcd0e9244607c43cc94f19592d336b8d2/MATT/Build_a_Campfire/Campfire_01.gif]]

1. On the Setup tab, remove the `Enter` trigger and add the `Double-Click` trigger.
2. Add your images to the `Images` tab. In my example here, the first image is the unlit one, while the second image is the lit one.
3. Add a [[Switch Tile Image|MATT-Switch Tile Image]], targeting the tile itself. For now, you can leave the `Change to` field on `next`.
4. Add an [[Activate/Deactivate|MATT-Activate Deactivate]] action; this example [[Uses Tagger|MATT-Use Tagger]] to target a light that has the tag `Light` on it. Change the `State` dropdown to `Toggle` for now.

Now the tile image should be synced up with the light and your campfire has a basic on/off button.

## Distance Filter

[[https://github.com/ironmonk88/monks-module-wiki/blob/c73958dfcd0e9244607c43cc94f19592d336b8d2/MATT/Build_a_Campfire/Campfire_02.gif]]

What if you don't want your players controlling the campfire from all the way across the map? Then add a [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]].

1. Add the [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]]; while you can use `Current Token` at this stage, it should be targeting the `Triggering Token` to future proof this action, and just to make it a habit.
