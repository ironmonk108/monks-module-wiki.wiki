[[https://github.com/ironmonk88/monks-module-wiki/blob/8e57ffc87f423bcff2d41037ae1346d417640e57/MATT/Sample_Tiles/Color_Selector_Hexcode/Color_Selector_Hexcode_Example.gif]]

# Color Selector (Hexcode)

A tile that lets you mass tint Tagged tiles using Tagger; the example just tints the tile itself.

Input your desired hexcode into the dialog box when triggered. Make sure to include the `#`.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/8e57ffc87f423bcff2d41037ae1346d417640e57/MATT/Sample_Tiles/Color_Selector_Hexcode/Color_Selector_Hexcode.png]]

### Actions

* [[Alter|MATT-Alter]]
  *  Attribute: `texture.tint`
    * Value: `= "{{value.hexcode}}"`
* [[Landing|MATT-Landing]]
* [[Show Dialog|MATT-Show Dialog]]

<div>

<details><summary>Click here to view the Show Dialog HTML</summary>
<p>

Copy & paste the code block into the Show Dialog's content field.

```
<form>
Please enter in a code
<input name="hexcode" />
</form>
```

</p>
</details>
</div>

## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```
{
  "width": 100,
  "height": 100,
  "z": 110,
  "rotation": 0,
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
      "tags": ""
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
          "action": "dialog",
          "data": {
            "dialogtype": "confirm",
            "title": "Color Selector",
            "content": "<form>\nPlease enter in a code\n<input name=\"hexcode\" />\n</form>",
            "yes": "Continue",
            "no": "",
            "for": "gm"
          },
          "id": "TL7z2luhkaRO3hpI"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "Continue",
            "stop": true
          },
          "id": "DOKrfC7PnPo661LW"
        },
        {
          "action": "alter",
          "data": {
            "entity": {
              "id": "tile",
              "name": "This Tile"
            },
            "attribute": "texture.tint",
            "value": "= \"{{value.hexcode}}\"",
            "chatMessage": false,
            "rollmode": "roll"
          },
          "id": "z6QCWAw8Rdkd6IlA"
        }
      ],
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
      "systemVersion": "2.1.5"
    }
  },
  "texture": {
    "src": "icons/svg/d20.svg",
    "tint": "#555555",
    "scaleX": 1,
    "scaleY": 1,
    "offsetX": 0,
    "offsetY": 0,
    "rotation": 0
  },
  "roof": false,
  "x": 300,
  "y": 1600,
  "id": "GjE9l3x1PpjCv6wC",
  "name": "Color_Selector_Hexcode",
  "visible": true,
  "img": "icons/svg/d20.svg",
  "thumbnail": "icons/svg/d20.svg"
}
```

</p>
</details>
</div>

## Page Last Updated
MATT 10.12