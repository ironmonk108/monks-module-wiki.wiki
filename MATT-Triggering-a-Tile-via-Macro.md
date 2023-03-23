# Triggering a Tile Via Macro

## ID Trigger

```js
// Replace the tile ID with the ID of the tile to be triggered.
canvas.tiles.get("tile ID").document.trigger({});
```

## ID Trigger, Requires Token

This one passes the selected token to the tile.

```js
// Replace the tile ID with the ID of the tile to be triggered.
// Requires a token to be selected when activated.
canvas.tiles.get("tile ID").document.trigger({tokens:[canvas.tokens.controlled[0].document], method: 'trigger'})
```

## ID Trigger at Specific Landing

Triggers the tile at a specific [[Landing|MATT-Landing]].

```js
// Replace the tile ID with the ID of the tile to be triggered.
let tile = canvas.tiles.get("tile ID);
tile.document.trigger({options: { landing: "test2"}});
```

## Tagger Trigger

```js
// Replace Test Tag with the Tag you're using.
// Only triggers the oldest tile with this particular Tag
Tagger.getByTag("Test Tag")[0].trigger({});
```

## Tagger Trigger, Requires Token

This one passes the selected token to the tile.

```js
// Replace Test Tag with the Tag you're using.
// Only triggers the oldest tile with this particular Tag
Tagger.getByTag("Test Tag")[0].trigger({tokens:[canvas.tokens.controlled[0].document], method: 'trigger'})
```

# Page Last Updated
* MATT 10.12