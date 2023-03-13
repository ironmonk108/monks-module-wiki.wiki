# Triggering a Tile Via Macro



## ID Trigger

```js
// Replace the tile ID with the ID of the tile to be triggered.
// Requires a token to be selected when activated.
canvas.tiles.get("tile ID").document.trigger({token:[canvas.tokens.controlled[0].document], method: 'Trigger'})``

<p>

## ID Trigger at Specific Landing

```js
// Replace the tile ID with the ID of the tile to be triggered.
let tile = canvas.tiles.get("tile ID);
tile.document.trigger({options: { landing: "test2"}});```

<p>

## Trigger Tile via Tag

// Macro by unknown
// Replace Test Tag with the Tag you're using.
Tagger.getByTag("Test ")[0].trigger({});