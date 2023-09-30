[[https://github.com/ironmonk88/monks-module-wiki/blob/30d8a74d4faed013fc4c739935094ed72ad18a8b/MATT/Sample_Tiles/UI_Button/UI_Button_Example.gif]]

# UI Button

Changes the image of the tile for the triggering player only. Other players will still see the original image unless they trigger the tile themselves.

Add your desired click trigger method, then add the respective [[auto-landing|https://github.com/ironmonk88/monks-module-wiki/wiki/MATT-Landing#automatic-landings]] for that click trigger following the [[Run Macro|MATT-Run Macro]] action to make it into a button; make sure the `Stop When Reached In Code` box is checked on the landing. Any actions you want running on the `click` trigger should follow the landing.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/30d8a74d4faed013fc4c739935094ed72ad18a8b/MATT/Sample_Tiles/UI_Button/UI_Button.png]]

### Setup Tab

* When: `Hover In` & `Hover Out`, and whatever click trigger you want.

### Actions

* [[Run Macro|MATT-Run Macro]]
  * The macro is included in the Active Tiles compendium as `Hover Over Script`.
    * Args: `image filepath`
    * Run as: `Triggering Player`

## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```
{
  "texture": {
    "src": "icons/anvil.png",
    "scaleX": 1,
    "scaleY": 1,
    "tint": null,
    "offsetX": 0,
    "offsetY": 0,
    "rotation": 0
  },
  "x": 2500,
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
          "action": "runmacro",
          "data": {
            "entity": {
              "id": "Compendium.monks-active-tiles.active-tile-macros.KC2QNFzjxNwrkXr0",
              "name": "Hover Over Script"
            },
            "args": "icons/vtt-512.png",
            "runasgm": "player"
          },
          "id": "SsaNAzj5qu5gffRb"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "matt-test",
      "system": "dnd5e",
      "coreVersion": "10.291",
      "systemVersion": "2.1.4"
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
  "id": "OuVGieeswOVxCUZg",
  "name": "UI_Button",
  "visible": true,
  "img": "icons/anvil.png",
  "thumbnail": "icons/anvil.png"
}
```

</p>
</details>
</div>

# Page Last Updated
MATT 10.20