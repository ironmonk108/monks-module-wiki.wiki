# Request Roll

Requests a roll from the selected tokens.

## [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly request a roll from a token.

* [[Tokens|Core-Tokens]]

### Triggering Token

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Triggering_Token.png]]

Use this to request a roll from the triggering token.

### Tokens Within Triggering Tile

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Tokens_Within_Tile.png]]

Use this to request a roll from all the tokens within the triggering tile.

### Player Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/0cf04e6b6c281d71bdb8aa4a8dfc2670b6f6e046/MATT/MATT_Targeting/Use_Player_Tokens.png]]

Use this to request a roll from all player tokens on the scene.

### Current Tokens

[[https://github.com/ironmonk88/monks-module-wiki/blob/994f704a34f4f1fa099eca4ff73eced1f1b01b75/MATT/MATT_Targeting/Use_Current_Action_Collection.png]]

Use this to request a roll from the `current token collection`.

### Use Tagger

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Use_Tagger.png]]

Use this to request a roll from all tokens with a Tag matching your [[Use Tagger|MATT-Use Tagger]] settings.

* [[Tokens|Core-Tokens]] <sup>Tagger</sup>

## Request

The drop-down will be populated with a list of rolls available in your system, along with basic dice rolls.

* D&D 5th Edition: Tool rolls are **not** available through the MATT UI.
* D&D 5th Edition: Initiative is **not** available, as the system has locked that function down.
* PF 2nd Edition: Lore rolls are **not** available through the MATT UI.

## DC

The target number the roll needs to meet or beat to succeed. This is required if this action is preceding a [[Redirect Request Results|MATT-Redirect Request Results]] action. Only the GM can see the DC.

* This field accepts [[Handlebar Expressions|MATT-Handlebar Expressions]].
* This field **does not** accept math; do the math in a preceding [[Set Variable|MATT-Set Variable]] action then use the variable for the DC.

## Flavor Text

Flavor text that appears at the top of the chat card.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

This text field accepts handlebar expressions, which can be used to customize the message based on existing data.

* ``{{token.name}}`` Sends the name of the triggering token to the message.
* ``{{user.name}}`` Sends the name of the triggering user to the message.

### Custom HTML

This field can be stylized with custom HTML.

## [[Roll Modes|https://foundryvtt.com/article/dice/]]

Who can see the roll.

## Bypass Dialog

If this is checked, it skips the Tokenbar dialog box.

If this is unchecked, the GM can select multiple skills when the dialog window is shown after triggering by `CTRL + right-click`, or `META + right-click` on Mac; the player will then be able to choose from among the selected skills which one to roll with.

* Doesn't work in Starfinder as of 0.5.2; they don't have an option in the system to bypass this.

## Auto-Roll

If this is checked, the dice automatically roll when the request is run.

## Continue With

Which tokens continue down the action thread.

* All Tokens
  * By using this action with this setting and following it with a [[Redirect Request Results|MATT-Redirect Request Results]] action, you can set up one action thread for tokens that succeed and another action thread for tokens that fail.
    * If you need more than just a binary pass/fail, see the Sample Tiles section at the bottom of this page.
* Tokens That Fail
* Tokens That Succeed

## Continue If
* Always
* Any Passed
* Any Failed
* All Failed
* All Passed

## Notes

* Requires [[Monk's Tokenbar]] to be installed and active.
* This action probably will not work in [[Sandbox System Builder|https://foundryvtt.com/packages/sandbox]]
* If on Pathfinder 2E, the "Preview D20 Rolls" setting can override auto roll settings from the tile for users. You need to uncheck it. This window is found by clicking "PF2e Player Settings" in the Game Settings tab.

# Sample Tiles That Use This Action

* [[Request Roll, Basic Success & Failures\|ST-Request Roll Basic Success and Failures]]
* [[Request Roll, Count Success & Failures\|ST-Request Roll Count Success and Failures]]
* [[Request Roll, Degrees of Success\|ST-Request Roll Degrees of Success]]
* [[Request Roll, Tiered Results\|ST-Request-Roll-Tiered-Results]]
* [[Split the Party Trap\|ST-Split the Party Trap]]

# Page Last Updated
* Foundry 13.350
* MATT 13.05
* Tokenbar 13.01