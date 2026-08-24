# TokenMagic FX Control

Applies or removes TokenMagic FX visual shaders and animated filters on tokens and tiles.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to select the entity to apply or remove the filter on; the following entity types are able to be targeted.

* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]

### This Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/This_Tile.png]]

Use this to target the tile itself.

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to target the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to target all tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to target all player tokens on the scene.

### Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to target the current action collection.

* Current [[Tiles|Core-Tiles]] Collection
* Current [[Tokens|Core-Tokens]] Collection 

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to target all entities that have a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tiles|Core-Tiles]] <sup>Tagger</sup>
* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## FX Filter

Choose the TokenMagic filter preset to apply or remove:

* **All**: Targets all supported presets (useful for bulk removal).
  * **$\color{Red}{\textsf{Warning}}$** Adding all FX to one or more entities can lead to lag and/or bricking the scene. Only use this with Remove Filter enabled.
* **Presets**: Includes a wide library of built-in presets:
  * *Adjustment*, *Air-Field*, *Annihilating Rays*, *Anti-Aura*, *Bevel*, *Bloomed Texture*, *Bloom*, *Blue-Rays*, *Blurred Texture*, *Blur*, *Bulge*, *Bulging Out*, *Chaos-Images*, *Chromatic-Field*, *Classic Rays*, *Clover*, *Color-Field*, *Distortion*, *Drift-In-Plans*, *Dropshadow*, *Earth-Field*, *Earth-Field-Top*, *Electric*, *Evil-Field*, *Fire*, *Fire-Aura*, *Fire-Field*, *Flames*, *Flood*, *Fumes*, *Glacial-Aura*, *Glow*, *Glowing Outline*, *Grid-Field*, *Hexa-Field*, *Images*, *Magic-Field*, *Mantle-Of-Madness*, *Oldfilm*, *Outline*, *Pixelate*, *Protoplasm*, *Pure-Fire-Aura*, *Pure-Fire-Aura-2*, *Pure-Ice-Aura*, *Rays*, *Scan*, *Shock*, *Shockwave*, *Smoke*, *Smoke Filaments*, *Smoke-Field*, *Smoky Area*, *Spectral-Body*, *Spectral-Images*, *Spider Web 1*, *Spider Web 2*, *Sunburst*, *Thick Fog*, *Twist*, *Warp-Field*, *Water-Field*, *Watery Surface*, *Watery Surface 2*, *Waves*, *Waves 2*, *Waves 3*, *Wild Magic*, *Zapshadow*, *Zone : Blizzard*, *Zone : Electricity*, *Zone : Fire*, *Zoomblur*.

## Remove Filter

* **Unchecked (Default)**: Adds or updates the selected filter on the targeted placeables via `TokenMagic.addUpdateFilters()`.
* **Checked**: Removes the selected filter preset (or all filters if **All** is chosen) via `TokenMagic.deleteFilters()`.

## Notes

* Requires [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]] to be installed and active.
* Requires [[Token Magic FX|https://foundryvtt.com/packages/tokenmagic/]] to be installed and active.
* Any issues with this action should be logged with [[FoundryFan Utilities|https://github.com/FlyingFree333/FoundryFan-Utilities]].


# Page Last Updated
* Foundry 13.360
* MATT 13.06
* FoundryFan Utilities 1.5.0