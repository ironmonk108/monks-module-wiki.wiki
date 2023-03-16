# WIP Action Threads & Current Entity Collection

TLDR on when to use `Current Tokens` vs `Triggering/other`; if the action is the first one in a new thread after being rejected by a previous filter, it should be `Triggering Token/other`. If the actions are in the same thread following a Filter & Check Entity Count, it should be `Current Tokens`.

Please note, actions following a [[Redirect Request Results]]'s Landing should still be `current tokens`;

Action Threads: A set of actions starting from the top of the tile 

## Triggering Token vs Current Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/d9c45230efead5609c6c5096df33f506b3a03234/MATT/Action_Threads/Single_Thread_Example.gif]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/16fe4e9ae6107cbe5bc0ceabf380847348179d8f/MATT/Action_Threads/Single_Thread.png]]

In the above example, there is a single action thread; the `Current Token` is also the `Triggering Token`. In this case, you could alternate `Current Token` and `Triggering Token` for every other action (this is not actually recommended). The token will be both hurt & healed for 1d4.

Now, lets add an [[attribute filter|MATT-Filter by Attributes]], a [[Check Entity Count|MATT-Check Entity Count]] to tell it what to do when the filter is met or not met, and a [[Landing|MATT-Landing]] (a reference point for the Check Entity Count) into the tile.

### Check Entity Thread

#### Example 01 Doesn't Work

[[https://github.com/ironmonk88/monks-module-wiki/blob/f28c8b187340061f7e87faa3e59669f18067c1a8/MATT/Action_Threads/Check_Entity_Branch_Example.gif]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/04060f95f14d6f12b37439e75f19c1378f2bc532/MATT/Action_Threads/Check_Entity_Branch_01.png]]

By adding the filter and the Check Entity Count, the action list now has two threads. When Valeros triggers the tile at full health, he passes the filter and is still hurt and healed. However, once he triggers it with 0 hitpoints, nothing happens. This is because the branch that was started with the Check Entity Count sending Valeros to the Landing doesn't have a `current token` yet. The Heal action there should be `Triggering Token` here since Valeros was rejected by the current action thread, and the `triggering token` needs to be added back in.

### Example 02 Does Work

[[https://github.com/ironmonk88/monks-module-wiki/blob/b39d4191f85b68111b6e721e4687ff40e32ddceb/MATT/Action_Threads/Check_Entity_Branch_Example_02.gif]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/b39d4191f85b68111b6e721e4687ff40e32ddceb/MATT/Action_Threads/Check_Entity_Branch_02.png]]

In the example above, Valeros is hurt and healed when he triggers the tile at full health, and is only healed if he triggers the tile at or below 9 health.

Now, lets stop Valeros from getting healed when he triggers the tile at full health and ensuring he only takes damage.

### Example 03 Separating the Threads

[[https://github.com/ironmonk88/monks-module-wiki/blob/0dba4568e7f7ecc437a9ea377f6c6df8e7aa9819/MATT/Action_Threads/Check_Entity_Branch_Example_03.gif]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/0dba4568e7f7ecc437a9ea377f6c6df8e7aa9819/MATT/Action_Threads/Check_Entity_Branch_03.png]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/0dba4568e7f7ecc437a9ea377f6c6df8e7aa9819/MATT/Action_Threads/Check_Entity_Branch_04.png]]

You have two options here; the first screenshot uses [[Stop Remaining Actions|MATT-Stop Remaining Actions]]. There's very little reason to insert this action here, as you can just check the `Stop When Reached In Code` box on the Landing, shown in the second screenshot with the black box on the Landing action, which functions exactly the same as adding the [[Stop Remaining Actions|MATT-Stop Remaining Actions]] does but with less clicks and less data needing to saved on the tile.

Now, lets add some trigger method based [[auto-landings|MATT-Landing#automatic-landings]]

### Auto-Landing Threads 01

[[https://github.com/ironmonk88/monks-module-wiki/blob/a7a7024129bcac9570a6d3c0c2815e83d67e57c4/MATT/Action_Threads/Auto_Landing_Example_01.gif]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/a7a7024129bcac9570a6d3c0c2815e83d67e57c4/MATT/Action_Threads/Auto_Landing_01.png]]

By adding another Landing in at the start and naming it `_enter` (it doesn't matter that the `Stop When Reached In Code` box is checked here, the thread starts from the landing), any token triggering the tile by entering it will start here. Renaming the failure Landing to `_exit` similarly will make any token triggering the tile by exiting will automatically start at that thread. An entering token will will be filtered by its health, and then redirected to the `_exit` Landing in this example. While the Heal action could be `current tokens` if they're triggering the tile by exiting, it will still need to be `triggering token` here due to the redirect above.

Now, lets add a `_click` trigger to the tile to make another thread.

### Auto-Landing Threads 02

[[https://github.com/ironmonk88/monks-module-wiki/blob/44b132ab0c5042a950c56688211ffd309295ab0e/MATT/Action_Threads/Auto_Landing_02.png]]

The `_click` trigger here will trigger whenever anyone clicks on the tile, regardless of their distance from the tile or whether they control a token on the scene. We can add a [[Check Entity Count|MATT-Check Entity Count]] to ensure the players can only trigger it if they control a token.

[[https://github.com/ironmonk88/monks-module-wiki/blob/44b132ab0c5042a950c56688211ffd309295ab0e/MATT/Action_Threads/Auto_Landing_03.png]]

So with the above setup, they'll only be able to trigger the tile by clicking if they have a token selected. We can add a [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]] above the Check Entity Count to make it so they also have to have their token close enough to the tile.

[[https://github.com/ironmonk88/monks-module-wiki/blob/44b132ab0c5042a950c56688211ffd309295ab0e/MATT/Action_Threads/Auto_Landing_04.png]]