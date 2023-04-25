# Variables

The [[Set Active Tiles Variable|MATT-Set Active Tiles Variable]] action allows you to store information in the tile, such as attribute values from the triggering token, and then reference them later in the action list, or even apply them to other entities.


## Uses


### [[Alter|MATT-Alter]]
The Alter action can adjust non-variable attributes relative to stored variables using the handlebar expression ``{{variable.valuename}}``, replacing `valuename` with the name entered. 

### [[Filter by Attributes|MATT-Filter by Attributes]]

To filter a tile by a saved variable, use `flags.monks-active-tiles.variables.Valuename` as the attribute path.


# Page Last Updated
* MATT 10.15