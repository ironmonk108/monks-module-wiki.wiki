# Door with Open and Closed Images

A [[door trigger|MATT-Triggering-a-Tile-via-Door]] to have your doors have open & closed images; this particular one needs the closed image to be the first one in the image, and the open image needs to be the second.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/c0479aa8a9a45bddf96d1c2b14c858bad5e54ae7/MATT/Sample_Tiles/Trigger_Happy/Trigger_Happy.png]]

### Setup Tab

* When: `Door Trigger` recommended but not required if the door directly targets the tile or uses Tagger.

### Actions

* [[Landing|MATT-Landing]]
* [[Switch Tile Image|MATT-Switch Tile Image]]

## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```
{
  "width": 100,
  "height": 200,
  "x": 350,
  "y": 3350,
  "z": 102,
  "rotation": 270,
  "alpha": 1,
  "hidden": false,
  "locked": false,
  "overhead": false,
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
  "flags": {
    "tagger": {
      "tags": [
        "Door Tile"
      ]
    },
    "betterroofs": {
      "brMode": 0,
      "manualPoly": "",
      "occlusionLinkId": "",
      "occlusionLinkSource": false
    },
    "perfect-vision": {
      "lighting": ""
    },
    "monks-active-tiles": {
      "active": true,
      "record": false,
      "restriction": "all",
      "controlled": "all",
      "trigger": [
        "",
        "door"
      ],
      "usealpha": false,
      "pointer": false,
      "pertoken": false,
      "minrequired": 0,
      "chance": 100,
      "actions": [
        {
          "action": "anchor",
          "data": {
            "tag": "_dooropen",
            "stop": true
          },
          "id": "LVrlShHQpLEIPwiA"
        },
        {
          "action": "attribute",
          "data": {
            "entity": {
              "id": "previous",
              "name": "Current tokens"
            },
            "collection": "walls",
            "attribute": "door",
            "value": "= 1"
          },
          "id": "EwdaPU5LUzUYU4Hl"
        },
        {
          "action": "exists",
          "data": {
            "entity": {
              "id": "previous",
              "name": "Current tokens"
            },
            "collection": "walls",
            "count": "> 0",
            "none": ""
          },
          "id": "BNYIx6MD5XKNR1dr"
        },
        {
          "action": "tileimage",
          "data": {
            "entity": "",
            "select": "2",
            "transition": "none",
            "speed": 1,
            "loop": 1
          },
          "id": "TFNUYYSmnN1XYO1L"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "_doorclose",
            "stop": true
          },
          "id": "c87fdQY9zxi0fwBS"
        },
        {
          "action": "tileimage",
          "data": {
            "entity": "",
            "select": "1",
            "transition": "none",
            "speed": 1,
            "loop": 1
          },
          "id": "gKDgyu5yqSYzOTb7"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "_doorsecret",
            "stop": true
          },
          "id": "S46mkYGrlfnor1NW"
        },
        {
          "action": "tileimage",
          "data": {
            "entity": "",
            "select": "3",
            "transition": "none",
            "speed": 1,
            "loop": 1
          },
          "id": "ikDjYaOrFIWqiybS"
        }
      ],
      "allowpaused": false,
      "files": [],
      "fileindex": 0
    },
    "tile-scroll": {
      "enableScroll": false,
      "scrollDirection": 0,
      "enableRotate": false,
      "scrollSpeed": 1,
      "repeat": 1,
      "pivotx": 0.5,
      "pivoty": 0.5,
      "offsetx": 0,
      "offsety": 0
    },
    "exportSource": {
      "world": "matt-test",
      "system": "dnd5e",
      "coreVersion": "10.291",
      "systemVersion": "2.1.5"
    }
  },
  "texture": {
    "src": null,
    "tint": null,
    "scaleX": 1,
    "scaleY": 1,
    "offsetX": 0,
    "offsetY": 0,
    "rotation": 0
  },
  "roof": false,
  "name": "Door_Open_Close_Images",
  "visible": true,
  "img": null,
  "id": "5M6Zqu8oSqUCHln5",
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

## Page Last Updated
MATT 10.12