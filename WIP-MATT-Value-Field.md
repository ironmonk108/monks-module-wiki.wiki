### Dice Notation

Value fields accept Foundry's rolling syntax and advanced dice modifiers.
  * https://foundryvtt.com/article/dice/
  * https://foundryvtt.com/article/dice-modifiers/
  * https://foundryvtt.com/article/dice-advanced/

[[Alter|MATT-Alter]] and [[Hurt/Heal|MATT-Hurt Heal]] include a UI for adjusting roll visibility; other actions you will need to include the specific roll type inside the double brackets; example ``[[/publicroll 1d4]]{label}]]``.

### Handlebar Expressions

All value fields accept [[Handlebar Expressions|MATT-Handlebar Expressions]].

### Math

Accepts math functions.

* `Clamp`
  * `= Math.clamped(({{entity.rotation}} + 10), 100, 200)`