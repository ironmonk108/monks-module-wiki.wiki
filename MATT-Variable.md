# Variables

The [[Set Active Tiles Variable|MATT-Set Active Tiles Variable]] action allows you to store information in the tile, such as attribute values from the triggering token, and then reference them later in the action list, or even apply them to other entities.


## Uses


### [[Alter|MATT-Alter]]
The Alter action can adjust non-variable attributes relative to stored variables using the handlebar expression ``{{variable.valuename}}``, replacing `valuename` with the name entered. 

[[https://github.com/ironmonk88/monks-module-wiki/blob/294ede97f410c501b1604041084f1c7d0dbd0333/MATT/Set_Variable_Examples/Set_Variable_Alter_Example.png]]

### [[Filter by Attributes|MATT-Filter by Attributes]]

To filter a tile by a saved variable, use `flags.monks-active-tiles.variables.Valuename` as the attribute path.

[[https://github.com/ironmonk88/monks-module-wiki/blob/294ede97f410c501b1604041084f1c7d0dbd0333/MATT/Set_Variable_Examples/Set_Variable_Filter_Attribute_Example.png]]

# Page Last Updated
* MATT 10.15