* "Why does X action not work when I test it as a player but it works perfectly as the GM?"
  * You're probably logging out as the GM and then just logging in as a player to test it. Some actions require a GM logged in. This is part of Foundry, and cannot be worked around currently. Any action in the action list on this wiki with <sup>GM</sup> following it requires a GM; there are also certain options for other actions that require a GM.
* "Why does my alter/elevation only set a value instead of increasing it?"
  * See [[Space is Important|MATT-Space is Important]].
* Why do my filters not work and always let the token through even if they don't meet the requirements?
  * Your `Check Entity Count` that follows is most likely set to check for `Triggering Token`. The triggering token is going to exist 99% of the time; it needs to be `Current Tokens` to only allow through a token that passed the preceding filters.