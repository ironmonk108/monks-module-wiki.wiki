# Current Action Collection

Arguably the hardest thing in MATT to define.

This page is not intended to cover every situation; it's just intended to include some common examples of a few logic & filter actions.

While `Current Tokens` will be being used from now on in examples, this same logic applies to other filterable entity types as well.

Each type of entity has it's own `Current Collection`, and they remain there until their collection is overwritten again, their action thread ends, the tile finishes running, or filters or a [[Set Active Tiles Current Collection|MATT-Set Active Tiles Current Collection]] is used to remove them. 

The various collection types include

* [[Actors|Core-Actors]]
* [[Drawings|Core-Drawings]]
* [[Items|Core-Items]]
* [[Journals|Core-Journals]]
* [[Lights|Core-Lights]]
* [[Macros|Core-Macros]]
* [[Notes|Core-Notes]]
* [[Playlists|Core-Playlists]]
* [[Sounds|Core-Sounds]]
* [[Templates|Core-Templates]]
* Text (the result of a roll table's text entry)
* [[Tiles|Core-Tiles]]
* [[Tokens|Core-Tokens]]
* [[Users|Core-Users]]
* [[Walls|Core-Walls]]

## Triggering Token vs Current Token

### When Either Works

[[https://github.com/ironmonk88/monks-module-wiki/blob/6c5996f6f7cf959ea6edf0974a0e7701cfb79ab6/MATT/Current_Action_Collection_Guide/Current_vs_Triggering_Example_01.gif]]

In this example, either target will work. The `Current Token Collection` includes the `Triggering Token`, so CTC works for the initial action; however, it is a good habit to just use `Triggering Token` if that is what you intend. 

[[https://github.com/ironmonk88/monks-module-wiki/blob/7cec2ac261403f30ccead52f3b9b771faf41cbb9/MATT/Current_Action_Collection_Guide/Current_Token_Collection_Dont_Do_This.png]]

This above setup works, but please do not do this. 

### Wrong Check Entity Count

[[https://github.com/ironmonk88/monks-module-wiki/blob/aee7c6006dfe0b6f29c2fe6defd58e9a95947687/MATT/Current_Action_Collection_Guide/Current_vs_Triggering_Example_02.gif]]

In this example, Amiri is tinted green despite not meeting the filter; this is because the [[Check Entity Count|MATT-Check Entity Count]] is set to `Triggering Token`, not `Current Token`. This means the check is only looking to make sure the triggering token exists, and Amiri's token does exist, so the action thread continues to the tint.

Merisiel currently does not meet the elevation filter, and because the [[Check Entity Count|MATT-Check Entity Count]] is looking for one or more `Current Tokens` that meet the preceding filter, the action thread stops.

### Wrong Filters

[[https://github.com/ironmonk88/monks-module-wiki/blob/f1cc1e86ec2004ce6c03abcdcad40c98857bd120/MATT/Current_Action_Collection_Guide/Current_vs_Triggering_Example_03.gif]]

Here, Amiri & Merisiel are both at elevation 11; and the tile filters are set up to only continue if a token is between 5 and 10 elevation. Notice that Amiri still being tinted; this is because the second filter is actually restarting the filter sequence by looking at the `triggering token` again, not at a `current token` that made it through the first filter in this sequence. Merisiel's second filter is `Current Token`, and thus she doesn't continue to get tinted.

### Rejected by Current Action Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/9df9e05cbc4bd5256b8ed132e0bfb5d01b8ad776/MATT/Current_Action_Collection_Guide/Current_vs_Triggering_Example_04.gif]]

In this example, if our tokens are not within the elevation range, the action thread is instead redirected to the Wrong Elevation [[Landing|MATT-Landing]].

Amiri is not tinted, while Merisiel is; this is because there is no `Current Token` yet in that action thread, so the initial action in this thread instead needs be `Triggering Token`.

## Loop Through Entities

[[https://github.com/ironmonk88/monks-module-wiki/blob/8a52e414f55aefe76d2632baef0c09a4611a4dc3/MATT/Current_Action_Collection_Guide/Loop_Through_Entities_Example_01.gif]]

When using [[Loop Through Entities|MATT-Loop Through Entities]], each entity in the collection will be sent through the specified action thread one at a time. So each one will be the only `Current Collection` in that thread when the actions are run, allowing different sets of code to run on each of them. In the above example, Amiri goes through the Loop thread and is tinted red, while Merisiel goes through the same thread and is tinted blue.

This is also an example of the `Current Text Collection` being used as the result of the [[Roll Table|MATT-Roll Table]] action being run each time.

## Position in List

[[https://github.com/ironmonk88/monks-module-wiki/blob/fd947edb7b4f464a1ba81e6558104537d558db27/MATT/Current_Action_Collection_Guide/Position_in_List_Example_01.gif]]

By using [[Position in the List|MATT-Position in the List]], we can narrow down a collection of multiple entities to a single one; here Merisiel is randomly selected to be be the `Current Token Collection` and continues on to be tinted red.

## Request Roll

## Set Current Collection

[[https://github.com/ironmonk88/monks-module-wiki/blob/4b49a4d110669eec0457c1bcbbdae700d4c20c46/MATT/Current_Action_Collection_Guide/Set_Current_Collection_Example_01.gif]]

In this example, Amiri, Merisiel, and Quinn are all inside the tile and get tinted green; by following this up with [[Set Active Tiles Current Collection|MATT-Set Active Tiles Current Collection]], we can add Ezren into the `Current Token Collection` and remove Merisiel from it. 

Ezren, Amiri, and Quinn end up tinted red, while Merisiel has to discover it isn't easy being green.