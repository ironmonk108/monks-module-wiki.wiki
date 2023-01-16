# Triggering a Tile Via Journal

[[https://github.com/ironmonk88/monks-module-wiki/blob/eea78300766792dacfc39282e88d84e37dc411ff/MATT/Triggering_Tile_via_Journal/Trigger_Tile_via_Journal_01.png]]

After saving, it will display like this.

[https://github.com/ironmonk88/monks-module-wiki/blob/eea78300766792dacfc39282e88d84e37dc411ff/MATT/Triggering_Tile_via_Journal/Trigger_Tile_via_Journal_02.png]]

## Currently Viewed Scene

Get the tile's ID and use the following `@Tile[Tile.tileIDhere]{Tile Trigger}` within the journal to trigger a tile on the current scene.

To get the tile ID, click the little book icon in the upper left of the tile configuration window).

## Different Scene

If you're trying to trigger a tile on a scene other than the currently viewed one, use `@Tile[Scene.DzVkAEbjkd3WGpuZ.Tile.km2q3635fCVMr4J2]{Tile Trigger}` instead; you need to replace the scene's ID with the scene that has the tile you want triggered.
