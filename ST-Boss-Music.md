# Boss Music

Place this tile over the entrance to your boss fight; upon being triggered by entering, the Tag will be added, and once combat is initiated (which should be with the boss at this point), it will trigger again and start your selected track.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/3475929d6e40af9d05feeabfc9d718550aae278b/MATT/Sample_Tiles/Boss_Music/Boss_Music.png]]

### Setup Tab

* When: `Enter` & `Combat Start`

### Actions

* [[Activate/Deactivate|MATT-Activate Deactivate]]
* [[Alter Tag|MATT-Alter Tag]]
* [[Check Entity Count|MATT-Check Entity Count]]
* [[Landing|MATT-Landing]]
* [[Playlist|MATT-Playlist]]

## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```
{
  "width": 100,
  "height": 100,
  "z": 7,
  "rotation": 0,
  "alpha": 1,
  "hidden": true,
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
        "Reset On",
        "Boss Music {#}"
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
        "enter",
        "combatstart"
      ],
      "allowpaused": false,
      "usealpha": false,
      "pointer": false,
      "pertoken": false,
      "minrequired": 0,
      "chance": 100,
      "actions": [
        {
          "action": "anchor",
          "data": {
            "tag": "_enter",
            "stop": false
          },
          "id": "78yMrdeSesUKGtev"
        },
        {
          "action": "exists",
          "data": {
            "entity": {
              "id": "tagger:Boss Music {#}",
              "match": "all",
              "scene": "_active",
              "name": "<i class=\"fas fa-tag fa-sm\"></i> Boss Music {#}"
            },
            "collection": "tokens",
            "count": "= 0",
            "none": ""
          },
          "id": "m3JXHq2JDwjXZQCr"
        },
        {
          "action": "tagger.execute",
          "data": {
            "entity": {
              "id": "tile",
              "name": "This Tile"
            },
            "tag": "Boss Music {#}",
            "state": "add"
          },
          "id": "p8mTWVRrzqiar12V"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "_combatstart",
            "stop": true
          },
          "id": "Np5fwn0Kqtig1hZq"
        },
        {
          "action": "exists",
          "data": {
            "entity": {
              "id": "tagger:Boss Music {#}",
              "match": "all",
              "scene": "_active",
              "name": "<i class=\"fas fa-tag fa-sm\"></i> Boss Music {#}"
            },
            "collection": "tokens",
            "count": "> 0",
            "none": ""
          },
          "id": "4JesT5SySa7TYhtz"
        },
        {
          "action": "playlist",
          "data": {
            "entity": {
              "id": "Playlist.wQ8be1TZNBpIamNz",
              "name": "Combat - Brutal"
            },
            "play": "play",
            "volume": 1,
            "loop": true
          },
          "id": "SEvk5zFsn3UlqDLF"
        },
        {
          "action": "tagger.execute",
          "data": {
            "entity": {
              "id": "tile",
              "name": "This Tile"
            },
            "tag": "Boss Music {#}",
            "state": "remove"
          },
          "id": "tIiXB2WlolSiYBhp"
        },
        {
          "action": "activate",
          "data": {
            "entity": "",
            "activate": "deactivate"
          },
          "id": "OzcIxhR0vK0slOLD"
        }
      ],
      "fileindex": 0,
      "files": []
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
      "systemVersion": "2.1.4"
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
  "id": "dvVWwTmK91FcPGZh",
  "name": "Boss Music",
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