# Split the Party

[[https://github.com/ironmonk88/monks-module-wiki/blob/0f635bbb6e47b0bfe0caa21102325b2997e9c037/MATT/Sample_Tiles/Split_the_Party_Trap/Split_the_Party_Trap_Example.gif]]

Requests a roll from each token within the tile, and teleports any who fail to a unique location. Requires a roll table set up with `Draw With Replacement` unchecked.

## Setup Required

[[https://github.com/ironmonk88/monks-module-wiki/blob/1a3d1f479e8593acf610676319ac66da2f99d8ec/MATT/Sample_Tiles/Split_the_Party_Trap/Split_the_Party_Trap.png]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/91e117c95648075f013fd21c6e132b9b0b400f1c/MATT/Actions/Teleport/Teleport_from_Roll_Table.png]]

### Actions

* [[Landing|MATT-Landing]]
* [[Loop Through Entities|MATT-Loop Through Entities]]
* [[Redirect Request Results|MATT-Redirect Request Results]]
* [[Request Roll|MATT-Request Roll]]
* [[Roll Table|MATT-Roll Table]]
* [[Teleport|MATT-Teleport]]

The [[Chat Message|MATT-Chat Message]] are for informative purposes only.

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
  "z": 100,
  "width": 300,
  "height": 300,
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
          "action": "monks-tokenbar.requestroll",
          "data": {
            "entity": {
              "id": "within",
              "name": "Tokens within Tile"
            },
            "request": "attribute:perception",
            "dc": 15,
            "flavor": "",
            "rollmode": "roll",
            "silent": true,
            "fastforward": true,
            "usetokens": "all",
            "continue": "always"
          },
          "id": "V5OLkRm7y5T21663"
        },
        {
          "action": "monks-tokenbar.filterrequest",
          "data": {
            "passed": "Pass",
            "failed": "Fail",
            "resume": ""
          },
          "id": "g5da2UDwy1MX1Sxs"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "Fail",
            "stop": true
          },
          "id": "8VyeM1t1t721wAD5"
        },
        {
          "action": "loop",
          "data": {
            "tag": "Teleport",
            "collection": "tokens",
            "resume": ""
          },
          "id": "9TEQzgspMsLk89uT"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "Teleport",
            "stop": true
          },
          "id": "sC8PFJQGGY6KYVxP"
        },
        {
          "action": "chatmessage",
          "data": {
            "flavor": "",
            "text": "Fail",
            "entity": "",
            "incharacter": false,
            "chatbubble": "true",
            "for": "all",
            "language": ""
          },
          "id": "npBcgwG4dtAxRzPQ"
        },
        {
          "action": "rolltable",
          "data": {
            "rolltableid": "RollTable.Lbm58FbO2VmLsPQ6",
            "quantity": 1,
            "rollmode": "roll",
            "chatmessage": true,
            "reset": true,
            "roll": false
          },
          "id": "JjtRNnamfbtVFcGL"
        },
        {
          "action": "teleport",
          "data": {
            "entity": {
              "id": "previous",
              "name": "Current tokens"
            },
            "location": {
              "id": "previous",
              "name": "Current Location"
            },
            "position": "random",
            "remotesnap": true,
            "animatepan": true,
            "deletesource": true,
            "preservesettings": false,
            "avoidtokens": false,
            "colour": ""
          },
          "id": "rOkIcJMLu4TmO7wI"
        },
        {
          "action": "anchor",
          "data": {
            "tag": "Pass",
            "stop": true
          },
          "id": "YOFfshztKjhk1PAd"
        },
        {
          "action": "chatmessage",
          "data": {
            "flavor": "",
            "text": "Pass",
            "entity": "",
            "incharacter": false,
            "chatbubble": "true",
            "for": "all",
            "language": ""
          },
          "id": "vzdjEkMPnBL9cILT"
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
  "id": "Ajwtv3sBQ5rXAOyU",
  "name": "Split_the_Party_Trap",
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