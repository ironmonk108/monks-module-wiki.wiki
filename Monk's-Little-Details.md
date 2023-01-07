# [[Monk's Little Details|https://foundryvtt.com/packages/monks-little-details]]

# Installation

Install the module via Foundry's Add-on Modules screen.

## Chat Timer

[[https://github.com/ironmonk88/monks-module-wiki/blob/195b4b03f5e611f49658ff89973f98b0b2c5d9f0/Monks_Little_Details/Chat_Timer/Chat_Timer_Example.gif]]

This feature also requires [[Library: Chat Commands|https://foundryvtt.com/packages/_chatcommands]] installed.

Allows ``/timer`` to be used as a chat command; this will produce a countdown timer in the chat window.
* ``/timer 5`` will produce a timer that counts up.
* ``/timer -5`` will produce a timer that counts down.
* ``/timer 5 Flavor`` will add flavor text to the timer that appears when it starts.
* ``/timer 5 (Followup)`` will add follow up text that appears when the timer ends.
* ``/timer 5 Flavor (Followup)`` will add both sets of text to the timer. Flavor text will appear once when the timer starts and again when the follow up appears.

This also adds the [[Chat Timer|MATT-Chat Timer]] action to [[Monk's Active Tile Triggers]].