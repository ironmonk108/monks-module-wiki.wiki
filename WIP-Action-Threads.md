# Action Threads

Actions can be organized into different action threads using [[Landings|MATT-Landing]] and the various logic functions.

## Basic Action Thread

[[https://github.com/ironmonk88/monks-module-wiki/blob/e83f68159cca98ca1d759b57c3c08cd70332df7c/MATT/Action_Threads/Basic_Action_Thread.png]]

Using the [[Light Switch|ST-Light Switch]] sample tile, we have an example of a single, basic action thread. It runs it's actions whenever it's triggered, regardless of any logic or filters.

We can add a [[distance filter|MATT-Filter Tokens by Distance]] to the start of it to make it only continue if a token is close enough.

### Basic Action Thread with Filter

[[https://github.com/ironmonk88/monks-module-wiki/blob/f8af222f0334da661fa37b3b0817d83ef3c30c08/MATT/Action_Threads/Basic_Action_Thread_w_Filter.png]]

By adding the distance filter there, we are telling the tile to only continue if at least one of the `current token collection` is within the specified distance from the tile. In this instance, the `current token collection` is also going to be the triggering token.

If we want to branch the action thread from here, we need to change the distance filter's `Continue If` dropdown to `Always Continue` and follow the filter up with a [[Check Entity Count|MATT-Check Entity Count]] (filter by distance has the check partially built in just due to how commonly it's used).

### Basic Action Thread with Branch

[[https://github.com/ironmonk88/monks-module-wiki/blob/7006cac266da538f07590e35526cab0390f961bf/MATT/Action_Threads/Basic_Action_Thread_w_Branch.png]]

Because the filter is set to `Always Continue`, we now need the [[Check Entity Count|MATT-Check Entity Count]] to tell it what to do if the desired filter wasn't met. The `Go To` field of the Check Entity Count is how to do that; you enter the *exact* name of a [[Landing|MATT-Landing]] that will be the start of a new action thread if the filter wasn't met.
