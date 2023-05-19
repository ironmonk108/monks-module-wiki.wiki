WIP

# Using Filters

The various filters included in MATT can be used in various ways; either alone, in sequence, or in tiers. Most of the filters need to be followed up with a [[Check Entity Count|MATT-Check Entity Count]] to decide what to do if the filters are met are not.

* [[Filter by Attributes|MATT-Filter by Attributes]]
* [[Filter by Condition|MATT-Filter by Condition]]
* [[Filter by Convenient Effect|MATT-Filter-by-Convenient-Effect]]
* [[Filter by Items in Inventory|MATT-Filter by Items in Inventory]]
* [[Filter by Token Trigger Count|MATT-Filter by Token Trigger Count]]

[[Filter Tokens by Distance|MATT-Filter Tokens by Distance]] actually has it's check built in; it does not need to be followed up with a [[Check Entity Count|MATT-Check Entity Count]] unlike the rest of the filter types.

## Single Filter

[[https://github.com/ironmonk88/monks-module-wiki/blob/8b6194a743a576cf7a874e390571c3b757e5f621/MATT/Using_Filters/Single_Filter.png]]

The example here filters the `Triggering Token` by whether `Key 1` is in their inventory, then the `Check Entity Count` following it decides whether to continue if there a `Current Token` that meets the previous filter. The action thread either continues to the `Unlock` text, or, should a token not have the key, the action thread is redirected to the `Missing_Key` landing, and a new thread starts there.

The `Unlock` actions here should be `Current Tokens`. Since the `Missing Key` landing is the start of a new action thread, the action should be `Triggering Token` if this is for a single token, otherwise you may need to set up another filter to select a different collection of `Tokens Within Tile`, `Player Tokens`, or `Tagged Tokens`. 


## Sequence of Filters

[[https://github.com/ironmonk88/monks-module-wiki/blob/e069eca0b4d691541815fc2b280414d2c971ed41/MATT/Using_Filters/Filter_Sequence.png]]

In this example, there are multiple filters in sequence that all have to be met for the tile to continue.

1. The triggering token has to be close enough to continue; this is not part of the filter sequence as [[Filter Tokens by Distance|MATT-Filter Tokens by Distance]] includes it's own `Continue If`. If the token is not close enough here, the action thread just stops, it does not go to the `Fail` landing.
2. Should a token be close enough, it then has to be named `Test PC` **and** have `Key 1` in its inventory.
3. If a token exists that meets both requires (passes the `Current Token` check in the [[Check Entity Count|MATT-Check Entity Count]], the thread continues to the `Pass` text. Should a token not meet either requirement, it is redirected to the `Fail` text.

You could also insert another [[Check Entity Count|MATT-Check Entity Count]] between each filter, and have it redirect to their own unique failure [[landing|MATT-Landing]] if you want different repercussions for not meeting specific requirements.

[[https://github.com/ironmonk88/monks-module-wiki/blob/74c1ae67bad72f970d9a6076695e84d00e32322f/MATT/Using_Filters/Filter_Sequence_Example.gif]]

## Tiers of Filters

[[https://github.com/ironmonk88/monks-module-wiki/blob/5855b8b1715fbb1d1822cb0aebef606a66ec1e45/MATT/Using_Filters/Filter_Tiers.png]]

In this example, the token can succeed just by having one of the four keys in their inventory. 

If the first key isn't found, it will continue trying each key until it finally reaches the `Missing_Key` [[landing|MATT-Landing]]. Each new filter needs to be `Triggering Token`, as there is not a `Current Token` in that thread.

# Page Last Updated
* MATT 10.15