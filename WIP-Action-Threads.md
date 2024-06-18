# Action Threads

Actions can be organized into different action threads using [[Landings|MATT-Landing]] and the various logic functions.

Examples below get overly complicated in order to demonstrate various interactions.

## Basic Action Thread

[[https://github.com/ironmonk88/monks-module-wiki/blob/1a4b2b88235f54e77c99f6feaa68337abe6b67f6/MATT/Action_Threads/Base_Action_Thread.png]]

When a tile is triggered, it starts at the top of the action list (unless auto-landings are involved, more on them later). This is the base action thread, and it will run all the actions in it until some kind of logic or event causes it branch or stop.

There is no limit to how many actions can be in an action thread.

## Subthreads

[[https://github.com/ironmonk88/monks-module-wiki/blob/afa249f26d011670529eff66a9836663837bc2af/MATT/Action_Threads/Subthread_Actions_01.png]]

By adding a [[Landing|MATT-Landing]] with `Stop When Reached in Code` *unchecked*, you can create Action Subthreads. Actions in a subthread will be run as part of the preceding thread, as well as any other threads that might redirect to this specific landing.

The landing here named `Kill Mode` is the start of the subthread.

[[https://github.com/ironmonk88/monks-module-wiki/blob/0d38cdd8018c43a917a33a62baa9aee10a4c9de9/MATT/Action_Threads/Subthread_Actions_02.png]]

With the module setting [[Show Landing Hightlight|MATT-Module-Settings#show-landing-highlight]] enabled, subthreads will be color coded up to level 9. Any past 10 will be grey just like 9.

[[https://github.com/ironmonk88/monks-module-wiki/blob/8863d3ed106e8ab87fec51f05427db553f386611/MATT/Action_Threads/Subthread_Actions_03.gif]]

There is no limit to subthreads, beyond what you can work with in the UI.