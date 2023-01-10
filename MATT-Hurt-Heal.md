[[https://github.com/ironmonk88/monks-module-wiki/blob/f92f7a9c07156792834edf350e27db233d7aa7eb/MATT/Actions/Add_to_Combat/Add_to_Combat_Example.gif]]

# Add to Combat

This action is used to hurt or heal tokens.

## Select Entity

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

The following entity types are able to be targeted.

* [[Tokens]] <sup>Tagger</sup>

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to select the triggering token as the action's target

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to select all tokens within the triggering tile as the action's target.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to select all player tokens on the scene as the action's target.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/e1076cce3f737f43320f7ce741bd4a1af2e56b48/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current tokens as the action's target.

### [[Use Tagger|MATT-Use Tagger]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all entities of a valid type with a matching Tag; see ``Select Entity`` above.

## Value

* Use a positive number to heal, and a negative number to hurt (add ``-`` in front of the number).
* Accepts Foundry's advanced dice modifiers.
  * https://foundryvtt.com/article/dice-modifiers/
  * https://foundryvtt.com/article/dice-advanced/
  * ``-Math.floor({{entity.actor.data.data.attributes.hp.value}}/2)`` for taking away half of their current hp (v9-v10 D&D 5E formula).
  * ``-[[(floor(1d8/2))]]`` for half damage rounded down. Replace ``floor`` with ``ceil`` to round up.

## Notes
* There is currently no way to use damage types. I recommend following Tyreal74's guide on setting up a [[[https://github.com/Tyreal74/FoundryStuff/wiki/Creating-Traps-with-Monks-Active-Tile-Triggers#creating-ranged-traps-with-sequencer-for-animations| Trap NPC]]] Actor with a properly set up [[MATT-Attack]]

## Page Last Updated
MATT 10.10