# [[Monk's Sound Enhancements|https://foundryvtt.com/packages/monks-sound-enhancements]]

Monk's Sound Enhancements adds various sound related features and enhancements to Foundry.

# Installation

Install the module via Foundry's Add-on Modules screen.

# Features

## Actor & Item Sounds

[[https://github.com/ironmonk88/monks-module-wiki/blob/3144d84c72742c3c65a52f4055dac8e3073c74e7/Monks_Sound_Enhancement/Actor_Sound/Actor_Sound.png]]

As of V13, this has been moved to the AppV2 window header.

Adds a new button for actors & items. Clicking this will bring up a new window to configure a specific sound for that entity. Once the sound is configured there, it can be played from that menu or from the right-click menu on that actor's token HUD. This also works with Foundry's Wildcard system, `your/path/here/*`.

[[https://github.com/ironmonk88/monks-module-wiki/blob/ecf3ef504bcba4887e5c41782c916e498119d318/Monks_Sound_Enhancement/Actor_Sound/Actor_Sound_Token_Menu.png]]

This also adds the [[Play Actor Sound|MATT-Play Actor Sound]] action to [[Monk's Active Tile Triggers]].

## Embedded Journal Sounds

Allows you embed buttons inside journals to play a sound file using the following formatting: 

`@Sound[filepath allowpause]{displayed text}`.

* `allowpause` is optional and determines if clicking the link while the sound is playing causes the file to pause or to stop.
* `{displayed text}` can be used to display text in the journal rather than the actual file path.

## Playlists Tab Features

### Hide Track Name

[[https://github.com/ironmonk88/monks-module-wiki/blob/cda0fd9f0a95da98c3e6034aef6f9289a24f92c6/Monks_Sound_Enhancement/Hide_Track_Name/Hide_Track_Name.png]]

By right-clicking a track to open it's configuration, you can check `Hide Name`; doing so will hide the name from players when its playing if you'd like to avoid spoilers.

Hiding the playlist will hide all the sounds within that playlist.

### Hotbar Macros

Dragging a track to the macro hotbar will create a macro to play that track, instead of creating a macro to open that track's configuration window.

### Sound Effects Slider

Adds a new sound effects slider to control the volume of various sounds.

* The [[Play Sound File|MATT-Play Sound File]] action from [[Monk's Active Tile Triggers]] uses this if Sound Enhancements is active.
* The journal sounds from [[Monk's Enhanced Journal]] uses this setting if Sound Enhancements is active.

### Sounds Tab

[[https://github.com/ironmonk88/monks-module-wiki/blob/c3974346e9eab235f4af0dc30f272530c896c289/Monks_Sound_Enhancement/Sounds_Tab.png]]

Adds the Sounds tab to the playlist configuration window. This is helpful when viewing a playlist that is in a compendium as you can now see what sounds are associated with the playlist before importing it.

* The play button allows you to preview the sound without having to broadcast it to your players through the Playlist interface.
* You can drag & drop individual sound tracks between playlists, or from a playlist within a compendium to an active playlist.
  * You can hold `shift` when dragging tracks between playlists to copy them instead of just moving them.
* The checkboxes can be used to import the playlist from a compendium with only the checked tracks instead of having to import the entire playlist.
 * The checkboxes can also be used with the right-click context menu to bulk delete tracks.
* If you are editing a sound file, dragging another sound file onto the sound config dialog will update all the information with the dropped sound information.

# Bug Reporting

Please feel free to contact me on Discord if you have any questions or concerns. ironmonk88#4075

If submitting a ticket, please do so on this module's GitHub [[here|https://github.com/ironmonk88/monks-sound-enhancements/issues]].

# License
This Foundry VTT module, written by Ironmonk, is licensed under [GNU GPLv3.0](https://www.gnu.org/licenses/gpl-3.0.en.html), supplemented by [Commons Clause](https://commonsclause.com/).

This work is licensed under Foundry Virtual Tabletop [EULA - Limited License Agreement for module development v 0.1.6](http://foundryvtt.com/pages/license.html).