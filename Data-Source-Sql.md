[[Images/SqlDataSourceConfig.png]]

SQL examples using the Umbraco database:

#### Umbraco Member Type Picker
    SELECT      id AS 'Key',
                [text] AS 'Label'
    FROM        umbracoNode
    WHERE       nodeObjectType = '366e63b9-880f-4e13-a61c-98069b029728'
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