# Item Filter

Filters the triggering token based on whether they have a specific item in their inventory.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/a199475c804ea0dea3f46f0877cda9dfd0f2616e/MATT/Sample_Tiles/Item_Filter/Item_Filter.png]]

### Actions

* [[Check Entity Count|MATT-Check Entity Count]]
  * `This needs to be `Current Token`, **not** `Current Item`. You're seeing if a token exists that meets the preceding filter; the Filter by Items has already checked the token for the item.
* [[Filter by Items in Inventory|MATT-Filter by Items in Inventory]]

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
  "x": 9000,
  "y": 2800,
  "z": 100,
  "width": 200,
  "height": 200,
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
        "enter"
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
          "action": "inventory",
          "data": {
            "entity": {
              "id": "token",
              "name": "Triggering Token"
            },
            "item": "Item",
            "count": "> 0",
            "quantity": ">= 1"
          },
          "id": "EzogGKC99JazHSTm"
        },
        {
          "action": "exists",
          "data": {
            "entity": "",
            "collection": "tokens",
            "count": "> 0",
            "none": ""
          },
          "id": "G29gCUJ2OcIW0vXQ"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "matt-test",
      "system": "pf2e",
      "coreVersion": "10.291",
      "systemVersion": "4.12.9"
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
  "id": "NVCbtpZF2AV9Vun1",
  "name": "Item_Filter",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

# Page Last Updated
MATT 11.19