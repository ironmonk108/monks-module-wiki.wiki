# Action Threads

Actions can be organized into different action threads using [[Landings|MATT-Landing]] and the various logic functions.

Examples below get overly complicated in order to demonstrate various interactions.

## Basic Action Thread

[[https://github.com/ironmonk88/monks-module-wiki/blob/cfc32006fc2e0172eca863034c8a32f4cedc5200/MATT/Action_Threads/Basic_Action_Thread.png]]

For now, this tile has a single trigger event; on `double-click`.

Here we have a single, basic thread that increases the elevation of the Triggering Token. It runs it's actions whenever it's triggered, regardless of any logic or filters. 

`Current Token Collection` will work for this initial action, but it is a good habit to get into just using Triggering Token if you intend that the Triggering Token is the target.

We can add a [[distance filter|MATT-Filter Tokens by Distance]] to the start of it to make it only continue if a token is close enough.

### Basic Action Thread with Filter

[[https://github.com/ironmonk88/monks-module-wiki/blob/cfc32006fc2e0172eca863034c8a32f4cedc5200/MATT/Action_Threads/Basic_Action_Thread_w_Filter.png]]

By adding the distance filter there, we are telling the tile to only continue if at least one of the `current token collection` is within the specified distance from the tile.

If we want to branch the action thread from here, we need to change the distance filter's `Continue If` dropdown to `Always Continue` and follow the filter up with a [[Check Entity Count|MATT-Check Entity Count]]. Filter by distance has the check partially built in just due to how commonly it's used; most other filters always need to be followed up with the [[Check Entity Count|MATT-Check Entity Count]].

### Basic Action Thread with Branch

[[https://github.com/ironmonk88/monks-module-wiki/blob/1f6d7edc25d9219f8abafd6ab5414687d061dd26/MATT/Action_Threads/Basic_Action_Thread_w_Branch.png]]

Because the filter is set to `Always Continue`, we now need the [[Check Entity Count|MATT-Check Entity Count]] to tell it what to do if the desired filter wasn't met. The `Go To` field of the Check Entity Count is how to do that; you enter the *exact* name of a [[Landing|MATT-Landing]] that will be the start of a new action thread if the filter wasn't met. Because `Stop When Reached` is checked on the Landing (this displays the black box after the landing name), the original action thread does not continue into this new one.

The [[Check Entity Count|MATT-Check Entity Count]]'s value here should generally be `> 0` to make it continue if a `current token` is found. It ***should not*** be the same as the value you entered in the preceding filters (it can be if both happen to be the same values).

While the chat message here will work regardless, this is the start of an entirely new action thread, and the target you select for the initial action in this branch will vary.

#### Additional Filters & Branches

[[https://github.com/ironmonk88/monks-module-wiki/blob/25bd91b12928f8ca8b17c3d079295c0b6e7504c1/MATT/Action_Threads/Action_Thread_Series_of_Filters.png]]

By adding in extra [[attribute filters|MATT-Filter by Attributes]], we can have different action threads for when the triggering token is at different elevations. 

The initial action in a new thread that was reached because the token was rejected by a filter needs to be Triggering Token/Tokens Within Tile/whatever you used to originally add the entity into the action list to begin with. `Current Token` will not work here, as the filters previously rejected the tokens from being added to the `current token collection`.

### Auto-Landings

By utilizing [[auto-landings|MATT-Landing#automatic-landings]] we can have different trigger methods, users, or various other criteria start their action threads at different points in the action list. Auto-landings start the action thread at the first valid one that is found that meets their requirements.

Now, let's add other trigger methods to this tile so it has the following: `enter`, `double-click`, and `exit`.

[[https://github.com/ironmonk88/monks-module-wiki/blob/4b412800c7c799a03460fbe2379569694ce66c7a/MATT/Action_Threads/Action_Thread_Auto_Landings.png]]

* Most users triggering this tile via `Double-click` will start at the top since there is no auto-landing here for this trigger method.
* `Enter` will start farther down at the `_enter` auto-landing, skipping the distance & elevation filters.
* `Exit` now has it's own completely separate action thread.
* Any users named `Steve` who triggers the tile via a method that is not `_enter` or `_exit` (so just `double-click`) will start at the `_Steve` landing and get hurt, because we don't like Steve.

The initial colorless action thread and the green action threads overlap, as do the blue & red action threads; this is because `Stop When Reached` is not checked on the `_enter` or `_Steve` landings. Depending on your setup, this may be detrimental and cause issues; in this instance, the targeting works regardless of which thread the actions are part of, but some instances may not work, especially if you're using group targets such as `Tokens Within Tile`.

## Redirect Request Results

[[https://github.com/ironmonk88/monks-module-wiki/blob/1032f415050c16e2564654c4e90609acb5fa05fc/MATT/Action_Threads/Action_Thread_Basic_Request.png]]

The initial action here should be Trigger Token/Player Tokens/Tokens With Tile/Tagger.

The redirect splits up the group of tokens based on their result and separates them into two different `current token collections`, and then sends each collection to their respective landing.

Any actions inside the `Pass` or `Fail` threads should probably be `Current Token Collection` in order to target the tokens in that thread's current collection. Unless you have a trap that punishes everyone if one person fails; then feel free to use Tokens Within Tile.