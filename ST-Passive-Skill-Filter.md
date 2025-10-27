# Passive Skill Filter

Filters the triggering token based on a passive skill; the example below will only continue if the triggering token's passive perception is 10 or greater.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/748ae4b1313130adac626b8348a1be26ba309896/MATT/Sample_Tiles/Passive_Skill_Filter/Passive_Skill_Filter.png]]

### Actions

* [[Check Entity Count|MATT-Check Entity Count]]
  * 99% of the time, just leave this on the default `> 0`.
* [[Filter by Attributes|MATT-Filter by Attributes]]
  * Attribute: `skills.prc.passive`
  * Value: `> #` or `>= #` your desired number. The space is needed.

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
            "attribute": "skills.prc.passive",
            "value": ">= 10"
          },
          "id": "SjpijIjVVLIMjrit"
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
  "x": 1700,
  "y": 3200,
  "id": "Y0S8npLu2XQvntKe",
  "name": "Passive_Skill_Filter",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

# Page Last Updated
* Foundry 13.450
* MATT 13.05