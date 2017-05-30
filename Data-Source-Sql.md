[[Images/SqlDataSourceConfig.png]]

SQL examples using the Umbraco database:

#### Umbraco Member Type Picker
    SELECT      id AS 'Key',
                [text] AS 'Label'
    FROM        umbracoNode
    WHERE       nodeObjectType = '9B5416FB-E72F-45A9-A07B-5A9A2709CE43'
    ORDER BY    Label

#### Umbraco Member Group Picker
    SELECT      id AS 'Key',
                [text] AS 'Label'
    FROM        umbracoNode
    WHERE       nodeObjectType = '366E63B9-880F-4E13-A61C-98069B029728'
    ORDER BY    Label

#### Umbraco Macro Picker
    SELECT      id AS 'Key',
                macroName AS 'Label'
    FROM        cmsMacro
    ORDER BY    Label

#### Hard-coded collection

    SELECT * FROM 
    (VALUES 
    	('key1', 'label3'), 
    	('key2', 'label3'), 
    	('key3', 'label3')
    ) x([Key], Label)


### Property Editors
* [[Sql CheckBox Picker|Property Editor Sql CheckBox Picker]]
* [[Sql DropDown Picker|Property Editor Sql DropDown Picker]]
* [[Sql Labels|Property Editor Sql Labels]]
* [[Sql PrefetchList Picker|Property Editor Sql PrefetchList Picker]]
* [[Sql RadioButton Picker|Property Editor Sql RadioButton Picker]]
* [[Sql TypeaheadList Picker|Property Editor Sql TypeaheadList Picker]]