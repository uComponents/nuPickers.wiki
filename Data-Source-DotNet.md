[[Data Sources]]

The DotNet Pickers can be configured with any custom class that implements IDotNetDataSource, for example:
```
using System.Collections.Generic;
using nuPickers.Shared.DotNetDataSource;

public class ExampleDotNetDataSource : IDotNetDataSource
{
  IEnumerable<KeyValuePair<string, string>> IDotNetDataSource.GetEditorDataItems(int contextId)
  {
    // return a collection of key / labels for picker
  }
}
```
[[Images/DotNetDataSourceConfig.png]]

In order to supply data to this method, string properties can be added to the class and marked with an attribute such that they are then rendered as additional options during the data-type configuration.
```
using System.Collections.Generic;
using nuPickers.Shared.DotNetDataSource;

public class ExampleDotNetDataSource : IDotNetDataSource
{
  [DotNetDataSource(Title="Example Property", Description="example description")]
  public string ExampleProperty { get; set; }

  IEnumerable<KeyValuePair<string, string>> IDotNetDataSource.GetEditorDataItems(int contextId)
  {
    // return a collection of key / labels for picker
  }
}
```
[[Images/DotNetDataSourceConfigProperty.png]]


__Example:__ [nuPickers Flickr Pickers](http://blog.hendyracher.co.uk/nupickers-flickr-pickers/)

### Property Editors
* [[DotNet CheckBox Picker|Property Editor DotNet CheckBox Picker]]
* [[DotNet DropDown Picker|Property Editor DotNet DropDown Picker]]
* [[DotNet Labels|Property Editor DotNet Labels]]
* [[DotNet PrefetchList Picker|Property Editor DotNet PrefetchList Picker]]
* [[DotNet RadioButton Picker|Property Editor DotNet RadioButton Picker]]
* [[DotNet TypeaheadList Picker|Property Editor DotNet TypeaheadList Picker]]