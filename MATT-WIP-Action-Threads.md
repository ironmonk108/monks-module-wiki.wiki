# WIP Action Threads & Current Entity Collection

TLDR on when to use `Current Tokens` vs `Triggering/other`; if the action is the first one in a new thread after being rejected by a previous filter, it should be `Triggering Token/other`. If the actions are in the same thread following a Filter & Check Entity Count, it should be `Current Tokens`.

Please note, actions following a [[Redirect Request Results]]'s Landing should still be `current tokens`;

Action Threads: A set of actions starting from the top of the tile 

## Triggering Token vs Current Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/d9c45230efead5609c6c5096df33f506b3a03234/MATT/Action_Threads/Single_Thread_Example.gif]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/16fe4e9ae6107cbe5bc0ceabf380847348179d8f/MATT/Action_Threads/Single_Thread.png]]

In the above example, there is a single action thread; the `Current Token` is also the `Triggering Token`. In this case, you could alternate `Current Token` and `Triggering Token` for every other action (this is not actually recommended). The token will be both hurt & healed for 1d4.

Now, lets add an [[attribute filter|MATT-Filter by Attributes]], a [[Check Entity Count|MATT-Check Entity Count]] to tell it what to do when the filter is met or not met, and a [[Landing|MATT-Landing]] (a reference point for the Check Entity Count) into the tile.