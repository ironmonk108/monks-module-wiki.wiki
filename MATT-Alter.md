# Alter

Alters the attributes of the selected entities.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly alter an entity; the following entity types are able to be targeted.

* [[Drawings|Core-Drawings]]
* [[Journals|Core-Journals]]
* [[Lights|Core-Lights]]
* [[Notes|Core-Notes]]
* [[Playlists|Core-Playlists]]
* [[Scenes|Core-Scenes]]
* [[Sounds|Core-Sounds]] 
* [[Templates|Core-Templates]]
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]], and by extension, [[Actors|Core-Actors]]
* [[Walls|Core-Walls]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to alter the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to alter the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to alter all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to alter all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to alter the current action collection.

* Current [[Actors|Core-Actors]] Collection
* Current [[Drawings|Core-Drawings]] Collection
* Current [[Items|Core-items]] Collection
* Current [[Journals|Core-Journals]] Collection
* Current [[Macros|Core-Macros]] Collection
* Current [[Playlists|Core-Playlists]]
* Current [[Scenes|Core-Scenes]] Collection
* Current [[Tiles|Core-Tiles]] Collection
* Current [[Tokens|Core-Tokens]] Collection 
* Current [[Walls|Core-Walls]] Collection 

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to alter all entities that have a Tag matching your [[Use Tagger|MATT-Use Tagger]]  settings and possess the attribute being altered.

* [[Drawings|Core-Drawings]] <sup>Tagger</sup>
* [[Lights|Core-Lights]] <sup>Tagger</sup>
* [[Notes|Core-Notes]] <sup>Tagger</sup>
* [[Sounds|Core-Sounds]] <sup>Tagger</sup>
* [[Templates|Core-Templates]] <sup>Tagger</sup>
* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>
* [[Walls|Core-Walls]] <sup>Tagger</sup>

## Attribute

Put the **exact** name of the attribute to be used here. Capitalization matters. You can find instructions for getting the attributes of *most* entity types [[here|Core-Foundry#entity-types]] on their respective pages.
* On supported systems, for basic operations, you don't need to include the full datapath; the attribute name is enough. 
  * For example, you don't need to use `tile.data.document.rotation` to rotate a tile; just use `rotation`.
  * Pathfinder 2E: You need to include `system.` at the start; `system.attributes.hp.value` for example.
* The auto-fill may not always be up-to-date or include all possible attributes. You can just manually type other attributes in.
* The links to the various entity types at the top of the page include instructions on finding attributes in the console.

## Value

* You will need to include an operator. [[Space is Important|MATT-Space is Important]].
  * `=`, `+`, `-`, are all operators.
* Accepts inline [[dice notation|Core-Dice]]; `[[/r 1d20]]`.
* You can do complex formula in the value field.
  * You can reference other attributes of the same entity in the formula; you will need the full datapath for the referenced attribute.
* For arrays, enter them as ``= #,#,#,#,`` no spaces (besides the one after the operator).
* For strings, place them inside quotation marks; `= "Name"`.
* `0` and `1` will be converted to boolean (0 = false, 1 = true) if the attribute is a boolean; you can also just use `True` and `False`.
* Accepts clamp function; `= Math.clamped(({{entity.rotation}} + 10), 150, 200)`. This would clamp the object's rotation between 150 and 200.

### Conditional Toggling

Toggles the attributes between the values; if the attribute is neither value when triggered, it will turn into the first one here, `10`.  Just leave `entity` as entity, don't replace it with the type you're targeting.
* `= ({{entity.elevation}} || 0) == 10 ? 20 : 10`

When toggling hexcodes, the letters need to be lowercase, the handlebars & codes need to be inside quotation marks, and the "0" inside the parentheses needs to be replaced with ""#ffffff". Example below.
* `= ("{{entity.texture.tint}}" || "#ffffff") == "#ff0000" ? "#0000ff" : "#ff0000"`


### [[Handlebar Expressions|MATT-Handlebar Expressions]]

This is only a few examples; check the handlebar expressions link above for more information.

* Use `{{{value.results.[0].description}}}` to use the description from a previous [[Roll Table|MATT-Roll Table]] action as the value.
* Use `{{variable.variableNameHere}}` to use a stored [[Variable|MATT-Set Active Tiles Variable]].
* Use `{{value.inputNameHere}}` to use the input of a previous [[Show Dialog|MATT-Show Dialog]]'s input.

## Notes

* This action only triggers when a Gamemaster-level user is logged in.
* This action probably will not work in [[Sandbox System Builder|https://foundryvtt.com/packages/sandbox]].
* Altering a linked token does **not** update the associated actor's prototype token.

# Sample Tiles That Use This Action

* [[Countdown\|ST-Countdown]]
* [[Color Selector (Color Picker)\|ST-Color Selector (Color Picker)]]
* [[Color Selector (Hexcode)\|ST-Color Selector (Hexcode)]]
* [[Elevation Toggle\|ST-Elevation Toggle]]
* [[Ooze Splitter\|ST-Ooze-Splitter]]
* [[Tooltip (Drawing)\|ST-Tooltip Drawing]]


# Page Last Updated
* Foundry 13.347
* MATT 13.05