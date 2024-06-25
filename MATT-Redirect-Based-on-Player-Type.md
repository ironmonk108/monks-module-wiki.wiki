# Redirect Based On Player Type

Redirects the action thread based the triggering player's access level.

## GM Redirect

Enter the name of a [[Landing|MATT-Landing]] here that GM level users will jump to.

* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]] to redirect to a landing whose name matches.

## Player Redirect

Enter the name of a [[Landing|MATT-Landing]] here that Player level users will jump to.

* Accepts [[Handlebar Expressions|MATT-Handlebar Expressions]] to redirect to a landing whose name matches.

## Notes

* $\color{red}{\textsf{Warning}}$: This action can result in [[Infinite Loops|MATT-Infinite Loops]] and crash your Foundry. Use responsibly.
* Each specific redirect is semi-optional; you can leave one of them blank to just have it end at this action instead.


## Page Last Updated
* Foundry 12.327
* MATT 12.01