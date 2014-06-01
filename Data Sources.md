Data Sources are used to supply a collection of Key / Label pairs to the Editor Controls (both the key and label are returned as strings).


## Enum

An enum can be configured by first selecting the assembly (or App_Code folder) to reflect, and then the specific enum:

[[Images/EnumDataSourceConfig.png]]

By default each enum item name and it's value are used for a label and key respectively - this behaviour can be overridden with optional attributes:
```
using nuComponents.Shared.EnumDataSource;

public enum ExampleColours
{
  [EnumDataSource(Key="#FF0000")]
  Red,

  [EnumDataSource(Key="#00FF00")]
  Green,

  [EnumDataSource(Enabled=false)]
  Blue,

  [EnumDataSource(Key="#7FFFD4", Label="Aqua Marine")]
  AuqaMarine  
}

```


## Relation
TODO:

## Sql


## Xml
