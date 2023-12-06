# Current Action Collection

Arguably the hardest thing in MATT to define.

I'll cover various examples below of when to use it, and when not to use it.

## Meet the Iconics

In the examples below, I'll be using various iconics from PF2.

## Triggering Token vs Current Token

If you have multiple tokens selected when triggering a tile, then all of them will be part of the `Triggering Token Collection`.

### When Either Works

[[https://github.com/ironmonk88/monks-module-wiki/blob/6c5996f6f7cf959ea6edf0974a0e7701cfb79ab6/MATT/Current_Action_Collection_Guide/Current_vs_Triggering_Example_01.gif]]

In this example, either target will work. The `Current Token Collection` includes the `Triggering Token`, so CTC works for the initial action; however, it is a good habit to just use `Triggering Token` if that is what you intend. 

## Filter & Check Entity Count 01

[[https://github.com/ironmonk88/monks-module-wiki/blob/aee7c6006dfe0b6f29c2fe6defd58e9a95947687/MATT/Current_Action_Collection_Guide/Current_vs_Triggering_Example_02.gif]]

In this example, Amiri is tinted green despite not meeting the filter; this is because the [[Check Entity Count|MATT-Check Entity Count]] is set to `Triggering Token`, not `Current Token`. This means the check is only looking to make sure the triggering token exists, and Amiri's token does exist, so the action thread continues to the tint.

Merisiel currently does not meet the elevation filter, and because the [[Check Entity Count|MATT-Check Entity Count]] is looking for `Current Token` that meets the preceding filter, the action thread stops.