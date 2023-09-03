[[https://github.com/ironmonk88/monks-module-wiki/blob/327ffbbfb86690c4e7f602681d070bb366a836eb/MATT/Sample_Tiles/Tooltip_Dialog/Tooltip_Dialog.gif]]

# Tooltip on Hover

Shows a dialog for the triggering user while their mouse cursor is within the tile.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/327ffbbfb86690c4e7f602681d070bb366a836eb/MATT/Sample_Tiles/Tooltip_Dialog/Tooltip_Dialog.png]]

### Setup Tab

* When `Hover In` & `Hover Out`

### Actions

* [[Close Dialog|MATT-Close Dialog]]
  * ID: Needs to be the same as the `Show Dialog`'s ID.
* [[Landing|MATT-Landing]]
* [[Show Dialog|MATT-Show Dialog]]
  * ID: Needs to be the same as the `Close Dialog`'s ID.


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
        "",
        "hoverin",
        "hoverout"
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
          "action": "anchor",
          "data": {
            "tag": "_hoverin",
            "stop": true
          },
          "id": "KoOOwo9GXTNRenBi"
        },
        {
          "action": "dialog",
          "data": {
            "dialogtype": "alert",
            "id": "Dialog",
            "title": "",
            "for": "token",
            "closeNo": true,
            "content": "Text",
            "file": "",
            "options": "",
            "width": "",
            "height": "",
            "yes": "",
            "no": "",
            "buttons": []
          },
          "id": "4VLjDvwRNIquIbre"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "_hoverout",
            "stop": true
          },
          "id": "H0ofRLycRegsxFhy"
        },
        {
          "action": "closedialog",
          "data": {
            "id": "Dialog",
            "for": "token",
            "trigger": "none"
          },
          "id": "SFA6AvalQL5NWxYN"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "module-assembly",
      "system": "pf2e",
      "coreVersion": "11.308",
      "systemVersion": "5.4.2"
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
  "id": "vsVKrnJn8xCFHFja",
  "name": "Tooltip_Dialog",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

# Page Last Updated
MATT 11.06