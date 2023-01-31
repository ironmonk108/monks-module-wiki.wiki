[[https://github.com/ironmonk88/monks-module-wiki/blob/0c8eaa9c2a7e5f17cf34c1df8b7d1e48979c20ce/MATT/Sample_Tiles/Light_Switch/Light_Switch_Example.gif]]

# Light Switch

Toggles a light, and optionally a sound.

The example shown [[uses Tagger|MATT-Use Tagger]] to target the light & sound using one action; if you are not using Tagger, you'll need two separate actions, one targeting the light and one targeting the sound.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/0c8eaa9c2a7e5f17cf34c1df8b7d1e48979c20ce/MATT/Sample_Tiles/Light_Switch/Light_Switch_Tagger.png]]

### Setup Tab

* When `Stop within tile`

### Actions

* [[Activate/Deactivate|MATT-Activate Deactivate]]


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
  "x": 1400,
  "y": 3000,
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
      "fileindex": 0,
      "actions": [
        {
          "action": "activate",
          "data": {
            "entity": {
              "id": "tagger:Light",
              "match": "all",
              "scene": "_active",
              "name": "<i class=\"fas fa-tag fa-sm\"></i> Light"
            },
            "activate": "toggle"
          },
          "id": "at0ASvdAxomqSMiv"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "another-matt-test",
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
  "id": "OTAjDtduKZkBudNj",
  "name": "Light Switch",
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