[[https://github.com/ironmonk88/monks-module-wiki/blob/30fdacfbafcdcd475f6952e94f1128d79fd37794/MATT/Actions/Attack/Attack_Example.gif]]

# Attack

Performs an attack using the selected attacker.

## [[Select Entity|MATT-Targeting#select-entity]] #1

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly attack a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to select the triggering token as the action's target.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to attack all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to attack all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to attack the current token collection.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to attack all tokens with a Tag matching your Use Tagger settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## [[Select Entity|MATT-Targeting#select-entity]] #2

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to select the entity performing the attack.

* [[Actors|Core-Actors]] in the directory or within a compendium.
* [[Tokens|Core-Tokens]]

## Attack

The dropdown list will be populated with a list of all valid items on the actor or token.

* D&D 5th Edition: The action must be one of the following types: ``Weapon``, ``Spell``, or ``Consumable``.

## Type of Action

* Chat Card
  * Just displays the chat card for the attack.
* Attack
  * Runs the attack using the attack settings of this action.
* Use
  * > No idea; I assume its here for some system or setting I don't know about. -Crow

## Show Chat Card

Shows the chat card for the item in addition to the attack roll.

## [[Roll Modes|https://foundryvtt.com/article/dice/]]

Who can see the roll.

## Fast Forward

Rolls without the prompt window popping up.

## Roll as Attack

Whether to have this setting on is just going to depend on your system. In D&D 5e, if using the [[MIDI-Quality of Life|https://foundryvtt.com/packages/midi-qol]] module and you want the attack to run using your MIDI settings, turn this on.

## Roll Damage

Attempts to roll if the attack roll exceeds the target's armor class.

## Notes

* This action probably will not work in [[Sandbox System Builder|https://foundryvtt.com/packages/sandbox]].
* This action does not work in the Basic Fantasy PRG system.
* This action may or may not work in [[Pathfinder 2E|https://foundryvtt.com/packages/pf2e]]. Currently there are issues and it tends to break when it does due to how often PF2 updates.
* If you're using D&D 5th Edition, running MIDI QoL, and this action fails, its probably because MIDI is enforcing weapon range. Disable it in MIDI's settings or place a token belonging to the attacker on the scene within the expected attack range.

# Page Last Updated

MATT 10.20