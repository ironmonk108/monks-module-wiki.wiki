# Play Actor Sound on Turn

Plays a token's associated Actor Sound on the start of their turn if they have one.

Note: This setup is mostly useless now, as Sound Enhancements now has an option for this.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/684ea4f07bd2cbe735dc3e240f84d071172f802b/MATT/Sample_Tiles/Player_Actor_Sound_on_Turn/Player_Actor_Sound_on_Turn.png]]

### Setup Tab

* When: `Combat Turn Start`

### Actions

* [[Play Actor Sound|MATT-Play Actor Sound]]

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
  "x": 2500,
  "y": 2200,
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
        "turn"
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
          "action": "monks-sound-enhancements.actor-sound",
          "data": {
            "entity": ""
          },
          "id": "bcJvi7XloSCQLZaO"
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
  "id": "ldaMUtagfixtALSD",
  "name": "Player_Actor_Sound_on_Turn",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

# Page Last Updated
* Foundry 13.347
* MATT 13.05
* Sound Enhancements 13.02