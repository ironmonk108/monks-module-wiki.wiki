[[https://github.com/ironmonk88/monks-module-wiki/blob/a2e2f983a784d9e8ba892da1da3b012a7be3828a/MATT/Actions/Hurt_Heal/Hurt_Heal_Example.gif]]

# Hurt / Heal

This action is used to hurt or heal tokens.


There is $\color{red}{\textsf{not}}$ any way to use damage types with this action.

[[https://github.com/ironmonk88/monks-module-wiki/blob/a396e92614b2b89f9652c4be58e04f9a370063b8/Misc/Upcoming_Breaking_Changes.png]]

While you can still use a space between the operator & the value in this action, it is going to be removed at some point in the future. Please make sure to update your tiles to remove the space.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly hurt or heal a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to hurt or heal the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to hurt or heal all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to hurt or heal all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to hurt or heal the current token collection.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to hurt or heal all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Value

* Use a positive number to heal, and a negative number to hurt (add ``-`` in front of the number).
* Do **not** use a space between the operator & the value.
* Accepts Foundry's advanced dice modifiers.
  * https://foundryvtt.com/article/dice-modifiers/
  * https://foundryvtt.com/article/dice-advanced/
* Accepts math & attribute references.
  * ``-Math.floor({{entity.actor.system.attributes.hp.value}}/2)`` for taking away half of their current hp (v10 D&D 5E formula).
  * ``-[[(floor(1d8/2))]]`` for half damage rounded down. Replace ``floor`` with ``ceil`` to round up.
* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].
  * ``{{variable.valuename}}`` Hurt or heal an amount equal to a stored [[variable|MATT-Variable]].

## Add Chat Message

Whether to create a chat message with the roll result. Only visible if dice notation has been used in the value. 

### [[Roll Modes|https://foundryvtt.com/article/dice/]]

Who can see the chat message and roll. Only visible if dice notation has been used in the value.

This setting is overridden by the triggering user's personal roll mode selector.

## Notes
* There is currently no way to use damage types. I recommend following [[Tyreal74's guide|https://github.com/Tyreal74/FoundryStuff/wiki/Creating-Traps-with-Monks-Active-Tile-Triggers]] on setting up a Trap NPC Actor with a properly set up [[Attack action|MATT-Attack]] if you need damage types.

# Page Last Updated
* Foundry 11.315
* MATT 11.25