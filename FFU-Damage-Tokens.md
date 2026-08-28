# Damage Tokens (5e)

Applies damage directly to targeted tokens using the native D&D 5e damage application system, respecting actor damage resistances, vulnerabilities, and immunities.

## Target Tokens*

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to select the entity to apply damage to; the following entity types are able to be targeted.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to damage the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to damage all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to damage all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to damage the `current token collection`.

* Current [[Tokens|Core-Tokens]] Collection 

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to damage all tokens that have a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Damage Formula*

Enter a static number or roll formula for the damage.

* Examples: `5`, `1d6+5`, or `[[1d6+1]]`.
* Accepts [[handlebar expressions|MATT-Handlebar Expressions]].
* Accepts [[variables|MATT-Variables]].

## Damage Type

Select the type of damage being dealt:

* **No Type (Ignores Traits)**: Deals raw typeless damage that ignores damage resistances, vulnerabilities, and immunities.
* **Standard Damage Types**: *Acid*, *Bludgeoning*, *Cold*, *Fire*, *Force*, *Lightning*, *Necrotic*, *Piercing*, *Poison*, *Psychic*, *Radiant*, *Slashing*, *Thunder*.

## Physical Weapon Properties (Conditional)

When a physical damage type (*Bludgeoning*, *Piercing*, or *Slashing*) is selected, additional property checkboxes become available:

* **Magical Damage?**: Marks the damage as magical to bypass non-magical physical resistances.
* **Silvered Weapon?**: Marks the damage as silvered.
* **Adamantine Weapon?**: Marks the damage as adamantine.

## Show Chat Summary?

* When enabled, posts a chat message summarizing the total damage taken by each targeted actor, noting traits such as *(Immune)*, *(Resistant)*, *(Vulnerable)*, or *(No Type)*.

### Visible to Players? (Conditional)

* Appears when **Show Chat Summary?** is enabled.
* When checked, the chat summary is public to all players.
* When unchecked, the summary is whispered to the GM.

## Notes

* This action requires the **D&D 5e** (`dnd5e`) game system and will not register if another system is active.
* Only tokens with an associated actor will be affected.
* Uses the native `actor.applyDamage()` method, automatically taking temporary HP into account.
* Any issues with this action should be logged with [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]].

# Page Last Updated
* Foundry 13.350
* MATT 13.06
* FoundryFan Utilities 1.5.0