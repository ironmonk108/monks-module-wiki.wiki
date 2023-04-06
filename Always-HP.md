# [[Always HP|https://foundryvtt.com/packages/always-hp]]

We're always updating HP. So I added a window that makes it easier to do that.

# Installation

Install the module via Foundry's Add-on Modules screen.

# Usage & Features

This module adds the Always HP window, to make adjusting HP more convenient. The header can be double-clicked to minimize the display.

[[https://github.com/ironmonk88/monks-module-wiki/blob/d0f15ea35516f293981e6e24ff3e66333d80cf9c/Always_HP/Always_HP_Window.png]]

## Display

* A single selected token will show the token name and current hp. Having multiple tokens selected will show the number of tokens selected.
* If a player has no token selected and only owns one token, it will default to showing the owned token.

When the window is visible can be modified in the system setting. It can also be toggled using the med-kit button on the token tools sidebar. 

[[https://github.com/ironmonk88/monks-module-wiki/blob/d0f15ea35516f293981e6e24ff3e66333d80cf9c/Always_HP/Always_HP_Toggle.png]]

## Skull Button
* Single click this to set the token's HP to 0. If enabled in the module settings, this will also mark the token defeated.
* Shift-click this to mark the token defeated without adjusting HP.
* Right-click this to set HP to 0 without marking the token defeated.

## Up & Down Arrows

* Adjusts the token's HP by the amount entered in the field.
* Optionally, and must be enabled in the module settings; you can double-click the respective arrows to completely heal or completely drain the token's HP if you are unable to right-click the skull or heart buttons.

## Heart Button
* Single click this to fully heal the token. If enabled in the module settings, this will also clear any death saves.
* Right-click this to fully heal the token without removing the token's defeated status.

## Text Field
* Hitting enter with a positive number, `+5` in the field will heal the token.
* Hitting enter with a positive number and a `t`, `+t5` in the field will apply tempory hp to the token.
* Hitting enter with a negative number, `-5` or a number lacking an operator, `5`, will hurt the token.

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/always-hp/issues]].

# Support

If you feel like being generous, stop by my <a href="https://www.patreon.com/ironmonk">patreon</a>.

Or [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R7BH5MT)

Not necessary but definitely appreciated.

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).