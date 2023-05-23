# Variables

The [[Set Active Tiles Variable|MATT-Set Active Tiles Variable]] action allows you to store information in the tile, such as attribute values from the triggering token, and then reference them later in the action list, or even apply them to other entities. You can also just use them to count various things, such as the number of successes or failures.

## Usage Examples

Here's a few examples of a variable being used; these are not the only actions that can make use of these, they're just intended as a demonstration. Most* actions with value or text fields can reference them.

* The `Location Details` window from Move, Pan Canvas, and Teleport does not.

### [[Alter|MATT-Alter]]
The Alter action can adjust non-variable attributes relative to stored variables using the handlebar expression ``{{variable.valuename}}``, replacing `valuename` with the name entered. 

[[https://github.com/ironmonk88/monks-module-wiki/blob/294ede97f410c501b1604041084f1c7d0dbd0333/MATT/Set_Variable_Examples/Set_Variable_Alter_Example.png]]

The above example moves the token by an amount equal to their current hitpoints.

### [[Chat Message|MATT-Chat Message]]

Displays the current value of the variable using the handlebar expression ``{{variable.valuename}}``.

[[https://github.com/ironmonk88/monks-module-wiki/blob/02f3d277a3e8d1c045ab98036b9e0c3ab3d4fa6e/MATT/Set_Variable_Examples/Set_Variable_Chat_Message_Example.gif]]

### [[Filter by Attributes|MATT-Filter by Attributes]]

To filter a tile by a saved variable, use `flags.monks-active-tiles.variables.Valuename` as the attribute path.

[[https://github.com/ironmonk88/monks-module-wiki/blob/294ede97f410c501b1604041084f1c7d0dbd0333/MATT/Set_Variable_Examples/Set_Variable_Filter_Attribute_Example.png]]

# Page Last Updated
* MATT 10.20