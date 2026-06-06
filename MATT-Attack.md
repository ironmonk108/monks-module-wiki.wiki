[[https://github.com/ironmonk88/monks-module-wiki/blob/30fdacfbafcdcd475f6952e94f1128d79fd37794/MATT/Actions/Attack/Attack_Example.gif]]

# Attack

Targets (as GM) then runs an attack or spell against the target(s) using the selected attacker.

## [[Select Entity|MATT-Targeting#select-entity]] #1 (Attackee)

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly attack a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to attack the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to attack all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to attack all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to attack the current token collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to attack all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## [[Select Entity|MATT-Targeting#select-entity]] #2 (Attacker)

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to select the entity performing the attack.

You can also drag & drop an actor to this field.

* [[Actors|Core-Actors]] in the directory or within a compendium.
* [[Tokens|Core-Tokens]]


## Attack

The dropdown list will be populated with a list of all valid items on the actor or token.

* D&D 5th Edition: The action must be one of the following types: ``Weapon``, ``Spell``, or ``Consumable``.
  * This **does not** include any `Feature` types that also happen to have a description calling them weapons; only things on the **Inventory** tab of the sheet are counted. You will have to recreate it as an actual `Weapon` type item to use it with this action.

## Type of Action

Different use options for the item; which option to use depends on your system and modules.

* Chat Card
  * Just displays the chat card for the attack.
* Attack
  * Runs the item as an attack.
  * $\color{Yellow}{\textsf{DnD 5e 5.x}}$ Use `Use` and not `Attack`. This option just creates a chat card thanks to 5e's changes for now.
* Use
  * Uses the item. $\color{Yellow}{\textsf{DnD 5e 5.x}}$ Currently attacks need to use this option instead of Attack; this was not intended by Monk and is the result of 5e's changes. May be changed in the future depending on the fix. 

## Show Chat Card

Shows the chat card for the item in addition to the attack roll.

## [[Roll Modes|https://foundryvtt.com/article/dice/]]

Who can see the roll.

## Fast Forward

Rolls without the prompt window popping up.

* PF2: does not auto-roll unless `Preview D20 Rolls` is disabled in the user configuration.

## Roll Damage

Automatically rolls damage if the attack roll exceeds the target's armor class.

* D&D 5E: this currently does nothing due to 5e's changes. 
* PF 2E: does not auto-roll unless `Preview Damage Rolls` is disabled in the user configuration.

## $\color{Yellow}{\textsf{Known Issues}}$

* This action may or may not work in [[Pathfinder 2E|https://foundryvtt.com/packages/pf2e]], depending on how many days its been since PF2e updated.
* This action currently does not work with MIDI's combat workflow modifications; any Attacks ran will not auto-roll damage, and possibly other issues. There is no ETA.

## Notes

* This action does not automatically apply damage on it's own; that will be up to your system or modules.
* This action probably will not work in [[Sandbox System Builder|https://foundryvtt.com/packages/sandbox]].
* This action does not work in the Basic Fantasy RPG system.
* If you're using D&D 5th Edition, running MIDI QoL, and this action fails, its probably because MIDI is enforcing weapon range. Disable it in MIDI's settings or place a token belonging to the attacker on the scene within the expected attack range.
* [[Automated Animations|https://foundryvtt.com/packages/autoanimations]] requires a token placed on the scene for animations to function.

# Page Last Updated
* Foundry 13.350
* MATT 13.05