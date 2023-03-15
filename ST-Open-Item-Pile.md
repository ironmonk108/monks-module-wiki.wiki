# Open Item Pile

Opens the [[Item Pile\|https://foundryvtt.com/packages/item-piles]] actor sheet specified in the macro; naturally this requires [[Item Piles\|https://foundryvtt.com/packages/item-piles]].

*Not* officially supported by MATT.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/300cf329902b40bb9f917abd2d41cb05fac56910/MATT/Sample_Tiles/Open_Item_Pile/Open_Item_PIle.png]]

### Actions

* [[Run Macro|MATT-Run Macro]]
  * Run as: `Triggering Player`

<div>

<details><summary>Click here to view the Macro</summary>
<p>

```
game.itempiles.API.renderItemPileInterface(game.actors.getName("Item Pile Actor Name Here"), {
  userIds: [game.user.id]
});
```

</p>
</details>
</div>

## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```
{
  "texture": {
    "src": null,
    "scaleX": 1,
    "scaleY": 1,
    "tint": null,
    "offsetX": 0,
    "offsetY": 0,
    "rotation": 0
  },
  "x": 2400,
  "y": 1500,
  "z": 100,
  "width": 100,
  "height": 100,
  "rotation": 0,
  "alpha": 1,
  "flags": {
    "tagger": {
      "tags": ""
    },
    "monks-active-tiles": {
      "active": true,
      "record": false,
      "restriction": "all",
      "controlled": "all",
      "trigger": [
        "",
        "dblclick"
      ],
      "allowpaused": false,
      "usealpha": false,
      "pointer": false,
      "pertoken": false,
      "minrequired": 0,
      "chance": 100,
      "fileindex": -1,
      "actions": [
        {
          "action": "runmacro",
          "data": {
            "entity": {
              "id": "Macro.aC5rwrftk3qr7Yp2",
              "name": "Open Item Pile"
            },
            "args": "",
            "runasgm": "player"
          },
          "id": "BIYKZcVTO6arEVJI"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "matt-test",
      "system": "dnd5e",
      "coreVersion": "10.291",
      "systemVersion": "2.1.4"
    }
  },
  "overhead": false,
  "roof": false,
  "occlusion": {
    "mode": 1,
    "alpha": 0,
    "radius": null
  },
  "video": {
    "loop": true,
    "autoplay": true,
    "volume": 0
  },
  "hidden": false,
  "locked": false,
  "id": "LkiOYnQz5nJHDUUS",
  "name": "Open_Item_Pile",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

## Page Last Updated
MATT 10.12