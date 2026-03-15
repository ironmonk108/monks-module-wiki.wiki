# [[Monk's Bloodsplats|https://github.com/ironmonk88/monks-bloodsplats]]

An add-on module for Foundry VTT; Displays dead creatures as bloodsplats to keep the battlefield clear of tokens.

# Installation

Install the module via Foundry's Add-on Modules screen.

## Usage & Features

### Bloodsplats

[[https://github.com/ironmonk88/monks-module-wiki/blob/d0657f1a4f198567523c709d771aaedbf6972c4d/Monks_Bloodsplats/Bloodsplats_Example.gif]]

When an NPC (not a PC) is killed (marked dead or defeated, not at 0 HP), replaces the skull with a bloodsplat and an optional token fading. Player tokens are not affected by this module.

[[https://github.com/ironmonk88/monks-module-wiki/blob/8ac1e1cee4ae0e0c8100be193c3a26d9204b6203/Monks_Bloodsplats/Bloodsplats_Comparison.png]]

The GM will always be able to see the token through the bloodsplat, and by default the player will only see the bloodsplat, but this is configurable in the settings if you'd rather the players see the token as well. Hiding the token is not using Foundry's show/hide system and is visual only; the token is still able to be clicked and targeted by players.

Bloodsplat color can adjusted globally in the module settings, and individually on the token configuration window. Use ``transparent`` to hide the bloodsplat on a specific token.

Bloodsplats will be disabled on a specific token if that token's sheet is currently configured to be an [[Item Pile|https://foundryvtt.com/packages/item-piles]] or a [[Merchant Sheet|https://foundryvtt.com/packages/merchantsheetnpc]].

Bloodsplats are removed by removing the dead/defeated condition from the token.

#### Custom Bloodsplats

Custom bloodsplats can be configured in the module settings. A folder of custom assets (WEBp format only) needs the filenames to be numbered, starting at `0`; `0.webp`, `1.webp`, etc.

#### Type Specific Bloodsplats

[[https://github.com/ironmonk88/monks-module-wiki/blob/5fe16f724d2a39c8bd175b3cbbb2ab7ce20bc56b/Monks_Bloodsplats/Bloodsplats_Types.png]]

You can configure different images & colors for different types of creatures. If a creature has more than one type, one of them will be randomly selected. If your system is unsupported, only the default selector will be available.

Supported Systems

* D&D 3.5e
* D&D 5e
* PF 1e
* PF 2e

### Disable Bloodsplat Tokens

Adds an option to disable any tokens with bloodsplats on them, preventing selecting, targeting, accidental movement, or opening of actor sheets while in combat. This can also be overridden locally by disabling the toggle button the on the left HUD.

[[https://github.com/ironmonk88/monks-module-wiki/blob/21662583f9c10aa69e2462f83ef2fb13fdcc0751/Monks_Bloodsplats/Disable_Bloodsplat_Tokens.png]]

### Remove Defeated Effects

Adds an option to remove any Sequencer or Token Magic FX from defeated tokens to help with Foundry performance.

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-bloodsplats/issues]].

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).