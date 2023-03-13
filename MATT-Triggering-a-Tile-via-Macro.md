# Triggering a Tile Via Macro

## ID Trigger

```js
// Replace the tile ID with the ID of the tile to be triggered.
canvas.tiles.get("tile ID").document.trigger({});
```

## ID Trigger, Requires Token

```js
// Replace the tile ID with the ID of the tile to be triggered.
// Requires a token to be selected when activated.
canvas.tiles.get("tile ID").document.trigger({token:[canvas.tokens.controlled[0].document], method: 'Trigger'});
```

## ID Trigger at Specific Landing

```js
// Replace the tile ID with the ID of the tile to be triggered.
let tile = canvas.tiles.get("tile ID);
tile.document.trigger({options: { landing: "test2"}});
```

## Trigger Tile via Tag

```js
// Macro by unknown
// Replace Test Tag with the Tag you're using.
Tagger.getByTag("Test Tag")[0].trigger({});
```

# Page Last Updated
* MATT 10.12