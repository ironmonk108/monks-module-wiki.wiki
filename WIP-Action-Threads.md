# Action Threads

Actions can be organized into different action threads using [[Landings|MATT-Landing]] and the various logic functions.

Examples below get overly complicated in order to demonstrate various interactions.

## Basic Action Thread

[[https://github.com/ironmonk88/monks-module-wiki/blob/1a4b2b88235f54e77c99f6feaa68337abe6b67f6/MATT/Action_Threads/Base_Action_Thread.png]]

When a tile is triggered, it starts at the top of the action list (unless auto-landings are involved, more on them later). This is the base action thread, and it will run all the actions in it until some kind of logic or event causes it branch or stop.

There is no limit to how many actions can be in an action thread.