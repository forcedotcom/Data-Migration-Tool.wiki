[Home](Home)
***

# Data Model Reference

|Key|Description|
|------|-----------|
|parent|Api name of the parent object | 
|externalIdField|[optional]: If you have externalid field, you can declare them |
|where|[optional]: You can filter the records using where clause |
|childs|Array of child objects |
|parentMappedField|Api name of parent object relationship |
|childObject|Api name of child object |
|sequence|[optional]: Sequence determines order if you have more than one parent |
|lookups|Array of lookups |
|lookupMappedField|Api name of lookup object relationship |
|lookupObject|Api name of lookup object |
|keys|Determines how to uniquely identify the lookup record. This can be a combination of multiple fields |
|unmappedFields|[optional]: If you may want to exclude certain fields during migration, add them herefields |