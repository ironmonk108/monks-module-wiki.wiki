[[https://github.com/ironmonk88/monks-module-wiki/blob/af1aba71240878fa530089116d2f1f7d4ed5ca22/MATT/Sample_Tiles/Countdown/Countdown_Example.gif]]

# Clock

A "mostly accurate" clock that will track tile trigger history via the tokens the hands are attached to; I chose this method instead of just a simple loop so that it stays consistent & doesn't go off-course across server restarts. While tile history usually isn't tracked during a [[Trigger Tile|MATT-Trigger Tile]], it can be tricked if there's a token involved in the loop.

This requires two other tiles with your hand images to be targeted; they are tagged `Small_Hand` and `Large_Hand` in the setup below.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/af1aba71240878fa530089116d2f1f7d4ed5ca22/MATT/Sample_Tiles/Countdown/Countdown.png]]

### Actions

* [[Alter|MATT-Alter]]
  * Attribute: `rotation`
    * Value: `+ 6`
* [[Check Tile Trigger Count|MATT-Check Tile Trigger Count]]
* [[Delay Actions|MATT-Delay Actions]]
* [[Jump to Landing|MATT-Jump to Landing]]
* [[Landing|MATT-Landing]]
* [[Reset Tile Trigger History|MATT-Reset Tile Trigger History]]
* [[Trigger Tile|MATT-Trigger Tile]]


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
  "y": 2000,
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
      "record": true,
      "restriction": "all",
      "controlled": "gm",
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
          "action": "alter",
          "data": {
            "entity": {
              "id": "tagger:Small_Hand",
              "match": "all",
              "scene": "_active",
              "name": "<i class=\"fas fa-tag fa-sm\"></i> Small_Hand"
            },
            "attribute": "rotation",
            "value": "+ 6",
            "chatMessage": false,
            "rollmode": "roll"
          },
          "id": "KiFrYn23tUJvMwrl"
        },
        {
          "action": "delay",
          "data": {
            "delay": "1"
          },
          "id": "EncItA7jlMDuX14u"
        },
        {
          "action": "triggercount",
          "data": {
            "count": "= 60",
            "unique": false,
            "none": "Second"
          },
          "id": "4xZSNOwoMJQOT7T1"
        },
        {
          "action": "alter",
          "data": {
            "entity": {
              "id": "tagger:Large_Hand",
              "match": "all",
              "scene": "_active",
              "name": "<i class=\"fas fa-tag fa-sm\"></i> Large_Hand"
            },
            "attribute": "rotation",
            "value": "+ 6",
            "chatMessage": false,
            "rollmode": "roll"
          },
          "id": "bU5oEcGqeGh55Gpu"
        },
        {
          "action": "resethistory",
          "data": {
            "entity": "",
            "token": {
              "id": "previous",
              "name": "Current tokens"
            }
          },
          "id": "O5aqSPdyuAmX3CkV"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "Second",
            "stop": false
          },
          "id": "kFrU6gfqqdjDlR8W"
        },
        {
          "action": "trigger",
          "data": {
            "entity": {
              "id": "tile",
              "name": "This Tile"
            },
            "token": "",
            "landing": "",
            "return": true
          },
          "id": "0w34EbmxfOESHunr"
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
  "id": "ftvAb220BbaeIIQt",
  "name": "Clock",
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