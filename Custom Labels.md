Custom labels offer the ability to customise the mark-up for each option in the [[Editor Control|Editor Controls]]; by default the label value is supplied by the [[Data Source|Data Sources]], but this can be overridden when specifying a **Label Macro** in the configuration:

![](https://raw.githubusercontent.com/wiki/uComponents/nuComponents/Images/CustomLabelsConfig.png)

When a macro is set, it's executed for each option in turn, and any resulting response is used for the label (if an empty response is returned then the option is removed - this has an additional benefit of being able to filter with custom logic).

Macros, when used for a Custom Label, can use any of the following optional parameters:
* _key_ - the key value of the current option being processed
* _keys_ - the full collection of all option keys
* _counter_ - the index of the current option being processed
* _total_ - the total number of options

## Example
As an example we'll use an Xml CheckBox Picker, configured to select Members, and use a Custom Label to add a profile image.

#### From
[[Images/CustomLabelExampleBefore.png]]
#### To
[[Images/CustomLabelExampleAfter.png]]


### Step 1 - Create a macro:
[[Images/CustomLabelExampleNewMacro.png]]

### Step 2 - Specify any Parameters that will be used:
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

### Step 4 - Set the Label Macro:
[[Images/CustomLabelExampleSetLabel.png]]

