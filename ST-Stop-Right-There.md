# Stop Right There

Stops token movement & pauses the game when a token enters it.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/a6b80bca92612b53aa90f3120717ceffaf2180a1/MATT/Sample_Tiles/Stop_Right_There/Stop_Right_There.png]]

### Setup Tab

* When `Enter`

### Actions

* [[Pause Game|MATT-Pause Game]]
* [[Stop Token Movement|MATT-Stop Token Movement]]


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
  "x": 2800,
  "y": 2100,
  "z": 100,
  "width": 100,
  "height": 100,
  "rotation": 0,
  "alpha": 1,
  "flags": {
    "tagger": {
      "tags": ""
    },
    "betterroofs": {
      "brMode": false,
      "occlusionLinkId": "",
      "occlusionLinkSource": false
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
          "action": "movement",
          "data": {
            "snap": true
          },
          "id": "BRA0aLgdluChhmoH"
        },
        {
          "action": "pause",
          "data": {
            "pause": "pause"
          },
          "id": "pQKR9Bj1wMaTPO12"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "matt-test",
      "system": "dnd5e",
      "coreVersion": "10.291",
      "systemVersion": "2.1.3"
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
  "id": "cMMPNzFeT4DAr45Z",
  "name": "Stop Right There",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

## Page Last Updated
MATT 10.11