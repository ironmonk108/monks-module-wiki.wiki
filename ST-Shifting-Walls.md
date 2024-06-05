[[https://github.com/ironmonk88/monks-module-wiki/blob/27c11bae0c6c14620ed90adc77f058006089e173/MATT/Sample_Tiles/Shifting_Walls/Shifting_Walls_Example.gif]]

# Shifting Walls

Random opens/closes whatever amount of secret doors you want; it will look like the walls are shifting to players. Requires all the doors to have a shared [[Tagger|MATT-Use Tagger]] Tag.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/27c11bae0c6c14620ed90adc77f058006089e173/MATT/Sample_Tiles/Shifting_Walls/Shifting_Walls.png]]

### Actions

* [[Change Wall/Door|MATT-Change Wall/Door]]
* [[Jump to Landing|MATT-Jump to Landing]]
  * There needs to be a limit here or you'll crash from an [[infinite loop|MATT-Infinite Loops]]. Loop amount should be however many doors you want toggled.
* [[Landing|MATT-Landing]]
* [[Position in the List|MATT-Position in the List]]
* [[Set Active Tiles Current Collection|MATT-Set Active Tiles Current Collection]]


## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```
No template included for this one currently.
```

</p>
</details>
</div>

# Page Last Updated
* Foundry 12.325
* MATT 12.01