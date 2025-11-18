[[https://github.com/ironmonk88/monks-module-wiki/blob/74fde4338081c9ba4aa4e405cfb8f13294fc3ca6/MATT/Actions/Show_Dialog/Show_Dialog_Example.gif]]

# Show Dialog

When triggered, prompts the selected user with a dialog box; following their input, the tile will jump to the appropriate [[landing|MATT-Landing]].

## Dialog Type

### Confirm

Displays dialog with yes/no boxes. This one can be customized to have additional buttons with custom HTML; once an option has been selected the yes button still needs to be pressed to confirm it.

The yes/no buttons can only be removed from this dialog type by using a custom HTML file (see [[MATT-Show-Dialog#custom-html]] below.

### Alert

Displays a message box with a check-mark that needs to be pressed before the tile will continue down the action list.

### Custom

Allows custom button layouts to be made without using custom HTML. This option does not include the confirmation, so users must choose their options carefully. See [[Buttons|MATT-Show-Dialog#buttons-custom-dialog-type-only]] below for information on adding and displaying buttons.

## ID

A unique identifier for the dialog window; this is used with the [[Close Dialog|MATT-Close Dialog]] action to remotely close the dialog window.

## Title

Text that displays in the header of the confirmation window.

## Content

Text that appears in the body of the confirmation window.

### [[Handlebar Expressions|MATT-Handlebar Expressions]]

The text field here accepts handlebar expressions, which can be used to customize the message based on existing data.

* ``{{actor.name}}`` Sends the name of the actor of the triggering token to the dialog.
* ``{{scene.name}}`` Sends the name of the scene to the dialog.
* ``{{token.name}}`` Sends the name of the triggering token to the dialog.
* ``{{user.name}}`` Sends the name of the triggering user to the dialog.
* ``{{{value.results.[0].name}}}`` If used following an [[Add Item|MATT-Add Item]] action, it will send the item name to the dialog.
* ``{{variable.valuename}}`` References a stored [[variable|MATT-Variable]].

### Custom HTML

This field accepts HTML that can be used to customize the dialog and display more choices. Just place the HTML in the content field.
* The user being prompted with the dialog must select one of the choices and then click yes; the tile will then continue to the appropriate [[landing|MATT-Landing]].
* Several examples of some HTML will be provided below.
* If using "row" or "column", replace them with "flexrow" or "flexcol" respectively. See Example 3.

The three examples below were all made to work with the `Confirm` type, and will not work with the other types without modification.

$\color{red}{\textsf{Warning}}$: As of V13, these examples are not valid, and will updated when able.

#### Example 01

[[https://github.com/ironmonk88/monks-module-wiki/blob/74fde4338081c9ba4aa4e405cfb8f13294fc3ca6/MATT/Actions/Show_Dialog/Show_Dialog_01.png]]

<details><summary>Click here to view HTML</summary>
<p>

```ruby
   <form>
  Choose your favorite dessert:
<input type="hidden" id="dialog-redirect" name="goto" />
  <button type="button" onclick="$('#dialog-redirect').val('Cake');">Cake</button>
  <button type="button" onclick="$('#dialog-redirect').val('Pie');">Pie</button>
</form>
```

</p>
</details>

#### Example 02

[[https://github.com/ironmonk88/monks-module-wiki/blob/c4c9f59f3ad576490c8828ada7e48108518775aa/MATT/Actions/Show_Dialog/Show_Dialog_02.png]]

<details><summary>Click here to view HTML</summary>
<p>

```ruby
   <form>
  Choose your favorite anchor:
<input type="radio" name="goto" value="anchor1" />
<label>Anchor1</label><br>
<input type="radio" name="goto" value="anchor2" />
<label>Anchor2</label><br>
<input type="radio" name="goto" value="anchor3" />
<label>Anchor3</label><br>
</form>
```

</p>
</details>

#### Example 03

[[https://github.com/ironmonk88/monks-module-wiki/blob/af76780bb857368198b233e1da14d9eaafaf17de/MATT/Actions/Show_Dialog/Show_Dialog_03.png]]

<details><summary>Click here to view HTML</summary>
<p>

```ruby
   <form>
  Choose your favorite dessert:
<input type="hidden" id="dialog-redirect" name="goto" />
        <div class="flexrow" style="background-color:#FFB695;">
  <button type="button" onclick="$('#dialog-redirect').val('Cake');">Cake</button>
  <button type="button" onclick="$('#dialog-redirect').val('Ice Cream');">Ice Cream</button>
        </div>
        <div class="flexrow" style="background-color:#96D1CD;">
  <button type="button" onclick="$('#dialog-redirect').val('Pie');">Pie</button>
 <button type="button" onclick="$('#dialog-redirect').val('Cookies');">Cookies</button>
	</div>
</form>
```

</p>
</details>

## HTML File

Accepts an HTML file to further customize the dialog window. 

The yes/no buttons can be removed from the `Confirm` type dialog by excluding them from your HTML file. Make sure its wrapped in a `form` tag, and use Javascript to submit that form. MATT will listen for a submit call to the form and use that instead of a button click.

## CSS Classes (Custom Dialog Type Only)

Allows you to attach style sheets to the dialog.

## Width (Custom Dialog Type Only)

Use this to set the width of the dialog window in pixels.

## Height (Custom Dialog Type Only)

Use this to set the height of the dialog window in pixels.

## Buttons (Custom Dialog Type Only)

Click `Add Button` to create a new button for the dialog. 

### Name

The text displayed on the dialog; it also accept HTML styling.

### Landing

The name of a [[Landing|MATT-Landing]] within the tile to jump to when the button is clicked. The `Landing` field is optional, and can be used to create "Do Nothing" buttons.

The `Name` fields

### Icon

Accepts a [[Font Awesome|https://fontawesome.com/]] icon to be displayed in front of the name; `fa-regular fa-circle-user`.

### Submit

The submit button will add any form data to the trigger data, while a regular button won't.

## For

Who gets to see the dialog when the action is run.

* Everyone
* Players Only
* GM Only
* Triggering Player
* Triggering Token Owner
* Current Tokens Owner
* Current Users

### [[Select Entity|MATT-Targeting#select-entity]]

[[https://github.com/ironmonk88/monks-module-wiki/blob/7da96cb66320223f9269a355f3b95f89e1819d8e/MATT/MATT_Targeting/Select_Entity.png]] 

Use this to directly target a user in the player list to have them see the dialog.

## On Yes Go To (Confirm Dialog Type Only)

Optionally, put the name of a [[landing|MATT-Landing]] within the same tile here (leave this blank if you are using custom HTML). 

## On No Go To (Confirm Dialog Type Only)

Optionally, put the name of a [[landing|MATT-Landing]] within the same tile here.

## On Close Go To

Optionally, put the name of a [[landing|MATT-Landing]] within the same tile here that will be jumped to when the dialog window is closed.

## Notes

* This action continues to store its text information when swapped into another action, even if that action does not contain a text field. It's recommended just deleting this action instead if you need to replace it with something else to help keep data sizes down.
* The input window doesn't resize. I suggest copying your custom HTML to another text editor, then copying it back in after editing.
* The `Closing Triggers No` checkbox was removed in 13.03 and replaced with the `On Close Go To` field.
* The `Content` section was removed in 13.03 and replaced with the `CSS Classes` field.

# Sample Tiles That Use This Action

* [[Color Selector (Color Picker)\|ST-Color Selector (Color Picker)]]
* [[Color Selector (Hexcode)\|ST-Color Selector (Hexcode)]]
* [[Image Selector\|ST-Image Selector]]
* [[Keypad\|ST-Keypad]]
* [[Options Dialog\|ST-Options Dialog]] 
* [[Password Input (Basic)|ST-Password-Input-(Basic)]]
* [[Random Gravestone Generator\|ST-Random Gravestone Generator]]
* [[Tooltip (Dialog)\|ST-Tooltip Dialog]]

# Page Last Updated
* Foundry 13.350
* MATT 13.06