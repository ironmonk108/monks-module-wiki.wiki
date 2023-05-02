WIP

# Using Filters

The various filters included in MATT can be used in various ways; either alone, in sequence, or in tiers.

## Single Filter

[[Filter Tokens by Distance|MATT-Filter Tokens by Distance]] actually has it's check built in; it does not need to be followed up with a [[Check Entity Count|MATT-Check Entity Count]].

## Sequence of Filters

[[https://github.com/ironmonk88/monks-module-wiki/blob/e069eca0b4d691541815fc2b280414d2c971ed41/MATT/Using_Filters/Filter_Sequence.png]]

In this example, there are multiple filters in sequence that all have to be met for the tile to continue.

1. The triggering token has to be close enough to continue; this is not part of the filter sequence as [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]] includes it's own `Continue If`. If the token is not close enough here, the action thread just stops, it does not go to the `Fail` landing.
2. Should a token be close enough, it then has to be named `Test PC` **and** have `Key 1` in its inventory.
3. If a token exists that meets both requires (passes the `Current Token` check in the [[Check Entity Count|MATT-Check Entity Count]], the thread continues to the `Pass` text. Should a token not meet either require, it is redirected to the `Fail` text.

[[https://github.com/ironmonk88/monks-module-wiki/blob/74c1ae67bad72f970d9a6076695e84d00e32322f/MATT/Using_Filters/Filter_Sequence_Example.gif]]

## Tiers of Filters