# Action Threads

Actions can be organized into different action threads using [[Landings|MATT-Landing]] and the various logic functions.

Examples below get overly complicated in order to demonstrate various interactions.

## Basic Action Thread

[[https://github.com/ironmonk88/monks-module-wiki/blob/89ea048b8735c21388cca220fa69315b9b66369d/MATT/Action_Threads/Base_Action_Thread.png]]

When a tile is triggered, it starts at the top of the action list (unless auto-landings are involved, more on them later). This is the base action thread, and it will run all the actions in it until some kind of logic or event causes it branch or stop.

There is no limit to how many actions can be in an action thread.

## Subthreads

[[https://github.com/ironmonk88/monks-module-wiki/blob/89fc7b374648f6926253d185c235a12a780164d0/MATT/Action_Threads/Subthread_Actions_01.png]]

By adding a [[Landing|MATT-Landing]] with `Stop When Reached in Code` *unchecked*, you can create Action Subthreads. Actions in a subthread will be run as part of the preceding thread, as well as any other threads that might redirect to this specific landing.

The landing here named `Kill Mode` is the start of the subthread.

[[https://github.com/ironmonk88/monks-module-wiki/blob/0d38cdd8018c43a917a33a62baa9aee10a4c9de9/MATT/Action_Threads/Subthread_Actions_02.png]]

With the module setting [[Show Landing Hightlight|MATT-Module-Settings#show-landing-highlight]] enabled, subthreads will be color coded up to level 9. Any past 10 will be grey just like 9.

[[https://github.com/ironmonk88/monks-module-wiki/blob/8863d3ed106e8ab87fec51f05427db553f386611/MATT/Action_Threads/Subthread_Actions_03.gif]]

There is no limit to subthreads, beyond what you can work with in the UI.

## Hard Stops

The action thread completely stops when it encounters one of the following:

### 1. Landing

[[https://github.com/ironmonk88/monks-module-wiki/blob/4ec7467e35abd8f39a443826241c0362b4f7afd9/MATT/Action_Threads/Stop_01.png]]

A [[Landing|MATT-Landing]] with `Stop When Reached in Code` *checked*. Having this checked will add the [[https://github.com/ironmonk88/monks-module-wiki/blob/d6942868f190b8f713cd24e7ad3e44158a40244e/MATT/Logic/Landing/Stop.png]] symbol to the end of the landing in the action list to signify that the landing is a stop. This will cause each Landing to just be the start of a brand new thread, instead of both a new thread and a subthread (more on new threads later).

### 2. Deactivate Itself

An [[Activate/Deactivate|MATT-Activate Deactivate]] that deactivates the tile itself. Any further actions in this action thread will have a red line through them to signify that they will not be run (this does not mean the actions cannot be run as part of another subthread).

Example below of a Deactivate that renders the following actions unreachable.

[[https://github.com/ironmonk88/monks-module-wiki/blob/80d4327a3160b4e50d65b11ddb3cba844570933d/MATT/Action_Threads/Stop_02.png]]

Example below of a Deactivate that *does not necessarily* render the following actions unreachable, as the actions are still part of the subthread and could be run from a different direction.

[[https://github.com/ironmonk88/monks-module-wiki/blob/80d4327a3160b4e50d65b11ddb3cba844570933d/MATT/Action_Threads/Stop_03.png]]

### 3. Stop Remaining Actions

Just like Deactivating itself, a [[Stop Remaining Actions|MATT-Stop Remaining Actions]] will cause the action thread to cease, and any actions following it to not run. This action does not display a red line crossing out the following actions in the same thread however. These actions can still be from an alternate action thread.

Example below of a [[Stop Remaining Actions|MATT-Stop Remaining Actions]] targeting the tile itself. 

[[https://github.com/ironmonk88/monks-module-wiki/blob/93bdc0e30f48389b1566e9dcdbd278331867c292/MATT/Action_Threads/Stop_04.png]]