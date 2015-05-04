An enum can be configured by first selecting the assembly (or App_Code folder) to reflect, and then the specific enum:

[[Images/EnumDataSourceConfig.png]]

By default each enum item name and it's value are used for a label and key respectively, although this behaviour can be overridden with optional attributes:
```
using nuPickers.Shared.EnumDataSource;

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

### Property Editors
* [[Enum CheckBox Picker|Property Editor Enum CheckBox Picker]]
* [[Enum DropDown Picker|Property Editor Enum DropDown Picker]]
* [[Enum Labels|Property Editor Enum Labels]]
* [[Enum PrefetchList Picker|Property Editor Enum PrefetchList Picker]]
* [[Enum RadioButton Picker|Property Editor Enum RadioButton Picker]]