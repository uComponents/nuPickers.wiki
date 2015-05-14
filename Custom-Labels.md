Custom labels (the [Monster Awesome](https://twitter.com/greystate/status/480970366152888320) feature) are optional but offer the ability to fully customise the mark-up for each item rendered by the [[Editor Control|Editor Controls]].

Normally the label for each item is supplied by the [[Data Source|Data Sources]], but this can be overridden by selecting a Macro for the Custom Label configuration.

When a Macro is set, it's executed for each item in turn and the resulting response used for the label (if an empty response is returned, then the item is excluded - this has (an unintended) but additional benefit of being able to filter out items).

### Example
As an example we'll use a CheckBox Picker configured to select Members, and use a Custom Label to add a profile image:

#### From:
[[Images/CustomLabelExampleBefore.png]]

#### Step 1 - Create a Macro:
[[Images/CustomLabelExampleNewMacro.png]]

#### Step 2 - Specify any Parameters that will be used:
Any of the following parameters can be used (but they must be specified within the Umbraco configuration if used):

* _contextId_ - the current document / media or member being edited
* _propertyAlias_ - the property alias of the picker
* _key_ - the key value of the current item being processed
* _label_ - the label value of the current item being processed
* _keys_ - the full collection of all item keys
* _counter_ - the index of the current item being processed
* _total_ - the total number of items

[[Images/CustomLabelExampleMacroParameters.png]]

#### Step 3 - Macro code:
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
#### Step 4 - Set the Custom Label:
[[Images/CustomLabelExampleSetLabel.png]]

#### To:
[[Images/CustomLabelExampleAfter.png]]
