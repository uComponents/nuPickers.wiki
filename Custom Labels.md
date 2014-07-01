Custom labels are optional but offer the ability to fully customise the mark-up for each item in the [[Editor Control|Editor Controls]]; by default the label value is supplied by the [[Data Source|Data Sources]], but this can be overridden by specifying a **Custom Label** in the configuration:

[[Images/CustomLabelsConfig.png]]

When a macro is set, it's executed for each item in turn, and the resulting response used for the label value (if an empty response is returned then the item is excluded - this has an additional benefit of being able to filter items with custom logic).

## Example
As an example we'll use an Xml CheckBox Picker, configured to select Members, and use a Custom Label to add a profile image.

#### From
[[Images/CustomLabelExampleBefore.png]]
#### To
[[Images/CustomLabelExampleAfter.png]]


### Step 1 - Create a Macro:
[[Images/CustomLabelExampleNewMacro.png]]

### Step 2 - Specify any Parameters that will be used:
A Macro for a Custom Label, can use any of the following optional parameters:
* _key_ - the key value of the current item being processed
* _keys_ - the full collection of all item keys
* _counter_ - the index of the current item being processed
* _total_ - the total number of items

[[Images/CustomLabelExampleMacroParameters.png]]

### Step 3 - Macro code:
```
@inherits Umbraco.Web.Macros.PartialViewMacroPage
@{
    IPublishedContent member = Umbraco.TypedMember(Model.MacroParameters["key"]);
    if (member != null)
    {        
        <img src="@(member.GetPropertyValue<string>("profilePicture"))" />
        <span>@member.Name</span>
    }
}
```

### Step 4 - Set the Custom Label:
[[Images/CustomLabelExampleSetLabel.png]]

