The **Xml Data** drop down specifies the source xml to use, this can be the built-in Umbraco _Content_, _Media_ or _Members_, or it can be from any _url_ or _file_ (in which case a further config field is shown).

Three XPath expressions are required to configure how key / labels are generated from the source xml. The first, **Options XPath** defines the node-set representing all of the options, whilst the remaining two, **Key XPath** and **Label XPath** are evaluated against each of these options in turn, where the first matched node value for each is used.

[[Images/XmlDataSourceConfig.png]]

## Example XPaths

All instances of typeOne : **//typeOne**

All instances of typeOne and typeTwo : **//*[self::typeOne or self::typeTwo]**