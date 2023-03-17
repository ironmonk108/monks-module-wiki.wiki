# Reference Player Count

Runs a macro that counts the number of active players; this can then be referenced in other actions with the handlebar expression `{{value.totalPlayers}}`.

Macro version 01 includes the GM in the count, while version 02 does not.

The example below includes [[Jumping|MATT-Jump to Landing]] to various [[Landings|MATT-Landing]] for different action threads based on the player count, though you can use this macro before other actions that accepts handlebar expressions, such as [[Check Entity Count|MATT-Check Entity Count]].

*Not* officially supported by MATT.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/1787124a2dc84175010dc85cdedd847545f7dde3/MATT/Sample_Tiles/Reference_Player_Count/Reference_Player_Count.png]]

### Actions

* [[Run Macro|MATT-Run Macro]]
* [[Jump to Landing|MATT-Jump to Landing]]
  * `{{value.totalPlayers}}`
* [[Landing|MATT-Landing]]
  * `Name`: The names must be numbers with this.

<div>

<details><summary>Click here to view Macro Version 01</summary>
<p>

```js
// Macro is intended to be run by MATT to return the player count which can then be referenced using {{value.totalPlayers}}
// This version includes the GM in the count.

return { totalPlayers: game.users.filter(u => u.active).length };
```

</p>
</details>
</div>

<div>

<details><summary>Click here to view Macro Version 02</summary>
<p>

```js
// Macro is intended to be run by MATT to return the player count which can then be referenced using {{value.totalPlayers}}
// This version does not include the GM in the count.

return { totalPlayers: game.users.filter(u => u.active && !u.isGM).length };
```

</p>
</details>
</div>

## [[Tile Template|MATT-Tile Templates]]

<div>

<details><summary>Click here to view Tile Template JSON Data</summary>

Copy & paste this into Notepad and save it as a `.JSON` file. Then import it using MATT's [[Tile Templates|MATT-Tile Templates]].

<p>

```js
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
  "x": 1900,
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
          "action": "runmacro",
          "data": {
            "entity": {
              "id": "Macro.CTR2xi7CKUsRWcPi",
              "name": "Count Players (MATT)"
            },
            "args": "",
            "runasgm": "unknown"
          },
          "id": "HANjEAucWqGGNNBg"
        },
        {
          "action": "goto",
          "data": {
            "tag": "{{value.totalPlayers}}",
            "limit": null,
            "resume": false
          },
          "id": "ZvXXldS9YWWakdxA"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "1",
            "stop": true
          },
          "id": "MsMkXIUjfLE0cLY5"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "2",
            "stop": true
          },
          "id": "TPEacunbEZEKE91B"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "3",
            "stop": true
          },
          "id": "BdQ44nDiujfWNQnA"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "4",
            "stop": true
          },
          "id": "R8RtCkG0VIeWYb2c"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "5",
            "stop": true
          },
          "id": "i5mcGm1I1LuZwGyc"
        }
      ],
      "files": []
    },
    "exportSource": {
      "world": "matt-test",
      "system": "pf2e",
      "coreVersion": "10.291",
      "systemVersion": "4.9.1"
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
  "id": "4iYVOSzLJVdG7vTR",
  "name": "Reference_Player_Count",
  "visible": true,
  "img": null,
  "thumbnail": "modules/monks-active-tiles/img/cube.svg"
}
```

</p>
</details>
</div>

## Page Last Updated
MATT 10.13