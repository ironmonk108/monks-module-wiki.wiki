[[https://github.com/ironmonk88/monks-module-wiki/blob/91ea9219ad87f0191f0207311d128df95dc8d270/MATT/Sample_Tiles/Slot_Machine_Basic/Slot_Machine_Basic_Example.gif]]

# Slot Machine (Basic)

A slot machine that runs different sets of actions depending on which images match.

## Setup Required (Main Tile)

[[https://github.com/ironmonk88/monks-module-wiki/blob/91ea9219ad87f0191f0207311d128df95dc8d270/MATT/Sample_Tiles/Slot_Machine_Basic/Slot_Machine_Basic_Main_Tile.png]]

### Actions

* Optional: [[Delay Actions|MATT-Delay Actions]]
  * Only needed if the Switch Tile Image has transitions.
* [[Landing|MATT-Landing]]
  * Name: `_failedlanding`
  * Name: A set of numbers separated by periods that corresponds with images on the wheel tiles. The tile index numbering starts at 0, not 1. Use as many numbers as you have "wheel" tiles.
    * You can add more landings with different matches if you want to get in-depth.
* [[Jump to Landing|MATT-Jump to Landing]]
  * Use as many `{{variable.valuename}}` as you have wheel tiles. Separate them with periods.
* [[Switch Tile Image|MATT-Switch Tile Image]]
  * Needs to switch all the "wheel" tiles at once [[using Tagger|MATT-Use Tagger]].
* [[Trigger Tile|MATT-Trigger Tile]]
  * This needs to trigger all of the "wheel" tiles via [[Tagger|MATT-Use Tagger]].

The [[Chat Message|MATT-Chat Message]] are for informative purposes only.

## Main [[Tile Template|MATT-Tile Templates]]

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
  "x": 2300,
  "y": 2600,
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
          "action": "dialog",
          "data": {
            "dialogtype": "confirm",
            "title": "",
            "content": "<form>\nPlease enter the password.\n<input name=\"password\" />\n</form>",
            "for": "token",
            "yes": "{{value.password}}",
            "no": ""
          },
          "id": "TQw09jmnUbbANguY"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "Password",
            "stop": true
          },
          "id": "PFxeF0jeNWotO8Lb"
        },
        {
          "action": "chatmessage",
          "data": {
            "flavor": "",
            "text": "Success",
            "entity": "",
            "incharacter": false,
            "chatbubble": "true",
            "for": "all",
            "language": ""
          },
          "id": "N2yTsIR1ytjssO65"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "_failedlanding",
            "stop": true
          },
          "id": "Jtv2hC3x4k6uiWif"
        },
        {
          "action": "chatmessage",
          "data": {
            "flavor": "",
            "text": "Failure",
            "entity": "",
            "incharacter": false,
            "chatbubble": "true",
            "for": "all",
            "language": ""
          },
          "id": "usdwNkQYsiRIG08A"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "module-assembly",
      "system": "pf2e",
      "coreVersion": "10.291",
      "systemVersion": "4.11.2"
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
  "id": "7kcPZyjuwaqaNL9O",
  "name": "10.16 Password Tile",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

# Page Last Updated
MATT 10.20