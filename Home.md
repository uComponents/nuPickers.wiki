nuPickers is a collection of Umbraco v7 property-editors, where each is comprised of a [[Data Source|Data Sources]] (to supply the options) and an [[Editor Control|Editor Controls]] (to present those options).

Each of the pickers can be configured to use a specific [[Save Format|Save Formats]] (csv, xml, json) and some support [[Relation Mapping]] (using Umbraco relations).
 
Most property-editors support [[Custom Labels]] (where each of the options presented can have fully customisable markup), and all can return a common [[Model]]. 


| Property Editor                                                               | Save Formats  | Relation Mapping | Custom Labels |
|:-----------------------------------------------------------------------------:|:-------------:|:----------------:|:-------------:|
| [DotNet Checkbox Picker](/uComponents/nuPickers/wiki//Property-Editor-DotNet-CheckBox-Picker)             |       X       |         X        |       X       |
| [DotNet DropDown Picker](/uComponents/nuPickers/wiki/Property-Editor-DotNet-DropDown-Picker)             |       X       |         X        |               |             
| [DotNet Labels](/uComponents/nuPickers/wiki/Property-Editor-DotNet-Labels)                               |       -       |         -        |       X       |             
| [DotNet PrefetchList Picker](/uComponents/nuPickers/wiki/Property-Editor-DotNet-PrefetchList-Picker)     |       X       |         X        |       X       |           
| [DotNet RadioButton Picker](/uComponents/nuPickers/wiki/Property-Editor-DotNet-RadioButton-Picker)       |       X       |         X        |       X       | 
| [DotNet TypeaheadList Picker](/uComponents/nuPickers/wiki/Property-Editor-DotNet-TypeaheadList-Picker)   |       X       |         X        |       X       |   
| [Enum CheckBox Picker](/uComponents/nuPickers/wiki/Property-Editor-Enum-CheckBox-Picker)                 |       X       |                  |       X       |    
| [Enum DropDown Picker](/uComponents/nuPickers/wiki/Property-Editor-Enum-DropDown-Picker)                 |       X       |                  |               |    
| [Enum Labels](/uComponents/nuPickers/wiki/Property-Editor-Enum-Labels)                                   |       -       |         -        |       X       |     
| [Enum PrefetchList Picker](/uComponents/nuPickers/wiki/Property-Editor-Enum-PrefetchList-Picker)         |       X       |                  |       X       |     
| [Enum RadioButton Picker](/uComponents/nuPickers/wiki/Property-Editor-Enum-RadioButton-Picker)           |       X       |                  |       X       |     
| [Json CheckBox Picker](/uComponents/nuPickers/wiki/Property-Editor-Json-CheckBox-Picker)                 |       X       |         X        |       X       |     
| [Json DropDown Picker](/uComponents/nuPickers/wiki/Property-Editor-Json-DropDown-Picker)                 |       X       |         -        |               |     
| [Json Labels](/uComponents/nuPickers/wiki/Property-Editor-Json-Labels)                                   |       -       |         -        |       X       |     
| [Json PrefetchList Picker](/uComponents/nuPickers/wiki/Property-Editor-Json-PrefetchList-Picker)         |       X       |         X        |       X       |     
| [Json RadioButton Picker](/uComponents/nuPickers/wiki/Property-Editor-Json-RadioButton-Picker)           |       X       |         X        |       X       |     
| [Json TypeaheadList Picker](/uComponents/nuPickers/wiki/Property-Editor-Json-TypeaheadList-Picker)       |       X       |         X        |       X       |     
| [Lucene CheckBox Picker](/uComponents/nuPickers/wiki/Property-Editor-Lucene-CheckBox-Picker)            |       X       |         X        |       X       |     
| [Lucene DropDown Picker](/uComponents/nuPickers/wiki/Property-Editor-Lucene-DropDown-Picker)             |       X       |         X        |               |     
| [Lucene Labels](/uComponents/nuPickers/wiki/Property-Editor-Lucene-Labels)                               |       -       |         -        |       X       |     
| [Lucene PrefetchList Picker](/uComponents/nuPickers/wiki/Property-Editor-Lucene-PrefetchList-Picker)     |       X       |         X        |       X       |      
| [Lucene RadioButton Picker](/uComponents/nuPickers/wiki/Property-Editor-Lucene-RadioButton-Picker)       |       X       |         X        |       X       |      
| [Lucene TypeaheadList Picker](/uComponents/nuPickers/wiki/Property-Editor-Lucene-TypeaheadList-Picker)   |       X       |         X        |       X       |     
| [Relation Labels](/uComponents/nuPickers/wiki/Property-Editor-Relation-Labels)                           |       -       |         -        |       X       |      
| [Sql CheckBox Picker](/uComponents/nuPickers/wiki/Property-Editor-Sql-CheckBox-Picker)                   |       X       |         X        |       X       |      
| [Sql DropDown Picker](/uComponents/nuPickers/wiki/Property-Editor-Sql-DropDown-Picker)                   |       X       |         X        |               |      
| [Sql Labels](/uComponents/nuPickers/wiki/Property-Editor-Sql-Labels)                                     |       -       |         -        |       X       |     
| [Sql PrefetchList Picker](/uComponents/nuPickers/wiki/Property-Editor-Sql-PrefetchList-Picker)           |       X       |         X        |       X       |      
| [Sql RadioButton Picker](/uComponents/nuPickers/wiki/Property-Editor-Sql-RadioButton-Picker)             |       X       |         X        |       X       |     
| [Sql TypeaheadList Picker](/uComponents/nuPickers/wiki/Property-Editor-Sql-TypeaheadList-Picker)         |       X       |         X        |       X       |  
| [Xml CheckBox Picker](/uComponents/nuPickers/wiki/Property-Editor-Xml-CheckBox-Picker)                   |       X       |         X        |       X       |    
| [Xml DropDown Picker](/uComponents/nuPickers/wiki/Property-Editor-Xml-DropDown-Picker)                   |       X       |         X        |               |              
| [Xml Labels](/uComponents/nuPickers/wiki/Property-Editor-Xml-Labels)                                     |       -       |         -        |       X       |      
| [Xml PrefetchList Picker](/uComponents/nuPickers/wiki/Property-Editor-Xml-PrefetchList-Picker)           |       X       |         X        |       X       |       
| [Xml RadioButton Picker](/uComponents/nuPickers/wiki/Property-Editor-Xml-RadioButton-Picker)             |       X       |         X        |       X       |     
| [Xml TypeaheadList Picker](/uComponents/nuPickers/wiki/Property-Editor-Xml-TypeaheadList-Picker)         |       X       |         X        |       X       |      

(a dash indicates that the feature isn't relevant, whilst an empty cell indicates that it could be implemented)
