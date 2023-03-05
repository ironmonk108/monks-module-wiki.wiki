# Elevation Filter

Filters the triggering token based on their elevation; the example below will only continue if the triggering token's elevation is in the range of 11-18.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/1d39908cb33f5ddc4cee9dfb1bbff33d0b0c5fc2/MATT/Sample_Tiles/Elevation_Filter/Elevation_Filter.png]]

### Actions

* [[Check Entity Count|MATT-Check Entity Count]]
* [[Filter by Attributes|MATT-Filter by Attributes]]
  * Attribute: `elevation`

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
  "x": 1700,
  "y": 2700,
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
        "enter"
      ],
      "allowpaused": false,
      "usealpha": false,
      "pointer": false,
      "pertoken": false,
      "minrequired": 0,
      "chance": 100,
      "fileindex": 0,
      "actions": [
        {
          "action": "attribute",
          "data": {
            "entity": {
              "id": "token",
              "name": "Triggering Token"
            },
            "collection": "tokens",
            "attribute": "elevation",
            "value": "> 10"
          },
          "id": "SjpijIjVVLIMjrit"
        },
        {
          "action": "attribute",
          "data": {
            "entity": {
              "id": "previous",
              "name": "Current tokens"
            },
            "collection": "tokens",
            "attribute": "elevation",
            "value": "< 19"
          },
          "id": "akHTbGDRwjoYahUT"
        },
        {
          "action": "exists",
          "data": {
            "entity": "",
            "collection": "tokens",
            "count": "> 0",
            "none": ""
          },
          "id": "RpwCoziTTAo4pF5A"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "matt-test",
      "system": "dnd5e",
      "coreVersion": "10.291",
      "systemVersion": "2.1.5"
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
  "id": "6QpMEnGvptk65dvF",
  "name": "Elevation_Filter",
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