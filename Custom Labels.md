Custom labels offer the ability to customise the mark-up for each option; by default the label value is supplied by the [[Data Source|Data Sources]], but this can be overridden when specifying a Label Macro in the configuration:

![](https://raw.githubusercontent.com/wiki/uComponents/nuComponents/Images/CustomLabelsConfig.png)

When a Label Macro is set, this macro is executed for each option in turn, and the resulting response is used for the label (if an empty response is returned then the option is removed - this has an additional benefit of being able to filter with custom logic).

Macros, when used for a Custom Label, can use any of the following optional parameters:
* _key_ - the key value of the current option being processed
* _keys_ - the full collection of all option keys
* _counter_ - the index of the current option being processed
* _total_ - the total number of options

