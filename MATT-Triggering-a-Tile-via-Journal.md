# Triggering a Tile Via Journal

[[https://github.com/ironmonk88/monks-module-wiki/blob/eea78300766792dacfc39282e88d84e37dc411ff/MATT/Triggering_Tile_via_Journal/Trigger_Tile_via_Journal_01.png]]

After saving, it will display like this.

[[https://github.com/ironmonk88/monks-module-wiki/blob/eea78300766792dacfc39282e88d84e37dc411ff/MATT/Triggering_Tile_via_Journal/Trigger_Tile_via_Journal_02.png]]

Clicking the link will trigger the tile.

## Currently Viewed Scene

To trigger a tile on your currently viewed scene, use `@Tile[Tile.tileIDhere]{Tile Trigger}` and replace `tileIDhere with the ID of the tile to be triggered.

To get the tile ID, click the little book icon in the upper left of the tile configuration window).

## Different Scene

If you're trying to trigger a tile on a scene other than the currently viewed one, use `@Tile[Scene.sceneIDhere.Tile.tileIDhere]{Tile Trigger}` instead; you need to `sceneIDhere` with the ID of the scene that has the tile you want triggered.

To get the scene ID, click the little book icon in the upper left of the scene configuration window).
