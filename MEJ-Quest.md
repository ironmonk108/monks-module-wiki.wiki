[[https://github.com/ironmonk88/monks-module-wiki/blob/db81b614b34198e983ecbb334d6e08f9fe9f77b3/Monks_Enhanced_Journal/Quest/Quest.png]]

# Quest

A journal for tracking quests, objectives, and rewards for completing the quest.

## Source

You can drag an actor sheet from the sidebar or a compendium to this journal to add that actor as the quest source. Right-clicking the source gives you the option to delete it.

## Status

Use this dropdown to change the quest's status. This will also change the color of the quest in the journal sidebar.

[[https://github.com/ironmonk88/monks-module-wiki/blob/b764bd2ceb2c22590c397a84c94d503e0d9986bf/Monks_Enhanced_Journal/Quest/Quest_Status_Colors.png]]

* Unavailable
* Available
* Completed
* Failed

Quest status can also be changed via [[Monk's Active Tile Triggers]]'s [[Change Quest Status|MATT-Change Quest Status]] action.

## Show to Players

If checked, players can see the quest.

## Display in Notifications

If checked, this quest shows in the Quest Tracker.


## Description Tab

See [[Description|MEJ-Description]].

## Objectives Tab

Click the `Add` button to bring up the objectives configuration window.

## Rewards Tab

Click the `+` button to add a new rewards tab; here you can drag items from the directory or a compendium to add them to the rewards.

Item data is stored entirely inside the journal instead of just being linked to.

### Assign Items to Loot Entity

Depending on your module settings, this will either add to the already set entity, or create a new entity containing all the loot from this quest. You can select to either use [[Loot|MEJ-Loot]] journals or [[Item Pile|https://foundryvtt.com/packages/item-piles]] actors.

This also accessible by right-clicking a note on the canvas that is linked to a quest journal.

## Relationships Tab

See [[Relationships|MEJ-Relationships Shops and Townsfolk]].

## Notes Tab

See [[Notes|MEJ-Notes]].

# Page Last Updated
MEJ 10.15