nuPickers is a collection of Umbraco v7 Property Editors, where each is comprised of a [[Data Source|Data Sources]] (to supply the options) and an [[Editor Control|Editor Controls]] (to present those options).
Each of the pickers can be configured to use a specific [[Save Format|Save Formats]] (csv, xml, json) and some support [[Relation Mapping]] (using Umbraco relations) and [[Custom Labels]] (where each of the options presented can have fully customisable markup).

There is a built-in Umbraco PropertyValueConverter that will return a [[Picker|https://github.com/uComponents/nuPickers/blob/release/source/nuPickers/Picker.cs]] object for the [[Model]]. 


| Property Editor                                                               | Save Formats  | Relation Mapping | Custom Labels |
|:-----------------------------------------------------------------------------:|:-------------:|:----------------:|:-------------:|
| [[DotNet CheckBox Picker|Property Editor DotNet CheckBox Picker]]             |       X       |         X        |       X       |
| [[DotNet DropDown Picker|Property Editor DotNet DropDown Picker]]             |       X       |         X        |               |             
| [[DotNet Labels|Property Editor DotNet Labels]]                               |       -       |         -        |       X       |             
| [[DotNet PrefetchList Picker|Property Editor DotNet PrefetchList Picker]]     |       X       |         X        |       X       |           
| [[DotNet RadioButton Picker|Property Editor DotNet RadioButton Picker]]       |       X       |         X        |       X       | 
| [[DotNet TypeaheadList Picker|Property Editor DotNet TypeaheadList Picker]]   |       X       |         X        |       X       |   
| [[Enum CheckBox Picker|Property Editor Enum CheckBox Picker]]                 |       X       |                  |       X       |    
| [[Enum DropDown Picker|Property Editor Enum DropDown Picker]]                 |       X       |                  |               |    
| [[Enum Labels|Property Editor Enum Labels]]                                   |       -       |         -        |       X       |     
| [[Enum PrefetchList Picker|Property Editor Enum PrefetchList Picker]]         |       X       |                  |       X       |     
| [[Enum RadioButton Picker|Property Editor Enum RadioButton Picker]]           |       X       |                  |       X       |     
| [[Json CheckBox Picker|Property Editor Json CheckBox Picker]]                 |       X       |         X        |       X       |     
| [[Json DropDown Picker|Property Editor Json DropDown Picker]]                 |       X       |         X        |               |     
| [[Json Labels|Property Editor Json Labels]]                                   |       -       |         -        |       X       |     
| [[Json PrefetchList Picker|Property Editor Json PrefetchList Picker]]         |       X       |         X        |       X       |     
| [[Json RadioButton Picker|Property Editor Json RadioButton Picker]]           |       X       |         X        |       X       |     
| [[Json TypeaheadList Picker|Property Editor Json TypeaheadList Picker]]       |       X       |         X        |       X       |     
| [[Lucene CheckBox Picker |Property Editor Lucene CheckBox Picker]]            |       X       |         X        |       X       |     
| [[Lucene DropDown Picker|Property Editor Lucene DropDown Picker]]             |       X       |         X        |               |     
| [[Lucene Labels|Property Editor Lucene Labels]]                               |       -       |         -        |       X       |     
| [[Lucene PrefetchList Picker|Property Editor Lucene PrefetchList Picker]]     |       X       |         X        |       X       |      
| [[Lucene RadioButton Picker|Property Editor Lucene RadioButton Picker]]       |       X       |         X        |       X       |      
| [[Lucene TypeaheadList Picker|Property Editor Lucene TypeaheadList Picker]]   |       X       |         X        |       X       |     
| [[Relation Labels|Property Editor Relation Labels]]                           |       -       |         -        |       X       |      
| [[Sql CheckBox Picker|Property Editor Sql CheckBox Picker]]                   |       X       |         X        |       X       |      
| [[Sql DropDown Picker|Property Editor Sql DropDown Picker]]                   |       X       |         X        |               |      
| [[Sql Labels|Property Editor Sql Labels]]                                     |       -       |         -        |       X       |     
| [[Sql PrefetchList Picker|Property Editor Sql PrefetchList Picker]]           |       X       |         X        |       X       |      
| [[Sql RadioButton Picker|Property Editor Sql RadioButton Picker]]             |       X       |         X        |       X       |     
| [[Sql TypeaheadList Picker|Property Editor Sql TypeaheadList Picker]]         |       X       |         X        |       X       |  
| [[Xml CheckBox Picker|Property Editor Xml CheckBox Picker]]                   |       X       |         X        |       X       |    
| [[Xml DropDown Picker|Property Editor Xml DropDown Picker]]                   |       X       |         X        |               |              
| [[Xml Labels|Property Editor Xml Labels]]                                     |       -       |         -        |       X       |      
| [[Xml PrefetchList Picker|Property Editor Xml PrefetchList Picker]]           |       X       |         X        |       X       |       
| [[Xml RadioButton Picker|Property Editor Xml RadioButton Picker]]             |       X       |         X        |       X       |     
| [[Xml TypeaheadList Picker|Property Editor Xml TypeaheadList Picker]]         |       X       |         X        |       X       |      

(a dash indicates that the feature isn't relevant, whilst an empty cell indicates that it could be implemented)
