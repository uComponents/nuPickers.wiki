Data Sources are used to supply a collection of Key / Label pairs to the [[Editor Controls]] (both the key and label are returned as strings).

## DotNet

## Enum

An enum can be configured by first selecting the assembly (or App_Code folder) to reflect, and then the specific enum:

[[Images/EnumDataSourceConfig.png]]

By default each enum item name and it's value are used for a label and key respectively, although this behaviour can be overridden with optional attributes:
```
using nuComponents.Shared.EnumDataSource;

public enum ExampleColours
{
  [EnumDataSource(Key="#FF0000")]
  Red,

  [EnumDataSource(Enabled=false)]
  Green,

  [EnumDataSource(Key="#7FFFD4", Label="Aqua Marine")]
  AuqaMarine  
}
```
## Json

## Lucene

## Relation
[[Images/RelationDataSourceConfig.png]]

## Sql

[[Images/SqlDataSourceConfig.png]]

## Xml

The **Xml Data** drop down specifies the source xml to use, this can be the built-in Umbraco _Content_, _Media_ or _Members_, or it can be from any _url_ or _file_ (in which case a further config field is shown).

Three XPath expressions are required to configure how key / labels are generated from the source xml. The first, **Options XPath** defines the node-set representing all of the options, whilst the remaining two, **Key XPath** and **Label XPath** are evaluated against each of these options in turn, where the first matched node value for each is used.

[[Images/XmlDataSourceConfig.png]]