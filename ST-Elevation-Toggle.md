[[https://github.com/ironmonk88/monks-module-wiki/blob/1b5c26b7fb62eb4a610a136226bc768eaf788e08/MATT/Sample_Tiles/Elevation_Toggle/Elevation_Toggle_Example.gif]]

# Elevation Toggle

When triggered, toggles the triggering token's elevation between the two values.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/1b5c26b7fb62eb4a610a136226bc768eaf788e08/MATT/Sample_Tiles/Elevation_Toggle/Elevation_Toggle.png]]

### Actions

* [[Alter|MATT-Alter]]
  * Attribute: `elevation`
    * Value: `= ({{entity.elevation}} || 0) == 0 ? 10 : 0`


## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```

```

</p>
</details>
</div>

## Page Last Updated
MATT 10.11