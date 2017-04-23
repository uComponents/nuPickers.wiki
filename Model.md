All property editors can return a [[Picker|https://github.com/uComponents/nuPickers/blob/release/source/nuPickers/Picker.cs]] object as their model.
This can be done using the built-in Umbraco PropertyValueConverter, or via the public constructor (supplying a content, media or memeber id together with a property alias): 

    @using nuPicker;

    var picker = new Picker(1000, "examplePicker");

There is also an extension method available on IPublishedContent:

    @using nuPicker;
    @using nuPickers.Extensions;

    var content new UmbracoHelper(UmbracoContext.Current).TypedContent(1000);        
    
    var picker = content.GetPicker("examplePicker);


The Picker object has a property "PickedKeys" which is a `IEnumerable<string>` this  collection will always contain the raw keys (id's etc) of the picked items.

For all of the typed models you will need to have a reference to nuPickers. 

## Rendering the nuPicker Raw Keys

### Strongly Typed IPublishedContent Model Example

    @{
        var pickedItems = Model.Content.GetPropertyValue<Picker>("myNuPickerPropertyAlias");
        <ul>
            @foreach (var item in pickedItems.PickedKeys)
            {
                <li>@item</li>
            }
        </ul>
    }

### DynamicPublishedContent Model Example

    @{
        var dynamicPickedItems = CurrentPage.myNuPickerPropertyAlias;
        <ul>
            @foreach (var item in dynamicPickedItems.PickedKeys)
            {
                <li>@item</li>
            }
        </ul>
    }

## Helper Methods ##

There are a number of helper methods within the "Picker" to make rendering easy.

### AsPublishedContent and AsDynamicPublishedContent

If your picked keys are either Umbraco Content, Media or Members then these methods will return them as IPublishedContent or DynamicPublishedContent, the method you need to use depends on if you are using strongly typed (`Model.Content`) or dynamic (`CurrentPage`) Umbraco models.

#### Strongly Typed IPublishedContent Model Example

    @{
        var pickedItems = Model.Content.GetPropertyValue<Picker>("myNuPickerPropertyAlias");
        <ul>
            @foreach (var item in pickedItems.AsPublishedContent())
            {
                <li>@item.Name - @item.GetPropertyValue("title")</li>
            }
        </ul>
    }

#### DynamicPublishedContent Model Example


	@{
	    var dynamicPickedItems = CurrentPage.myNuPickerPropertyAlias;
	    <ul>
	        @foreach (var item in dynamicPickedItems.AsDynamicPublishedContent())
	        {
	            <li>@item.Name - @item.title</li>
	        }
	    </ul>
	}

### AsEnums&lt;T&gt; and AsEnums

If you are using the Enum Pickers then you can use these methods to easily be returned the Enum that was selected

#### Strongly Typed IPublishedContent Model Example

	@{
	    var pickedEnums = Model.Content.GetPropertyValue<Picker>("enumCheckboxPicker");
	    <ul>
	        @foreach (var myEnum in pickedEnums.AsEnums<MyEnumType>())
	        {
	            <li>@myEnum</li>
	        }
	    </ul>
	}

#### DynamicPublishedContent Model Example
	
	@{
	    var pickedEnums = CurrentPage.enumCheckboxPicker;
	    <ul>
	        @foreach (var myEnum in pickedEnums.AsEnums())
	        {
	            <li>@myEnum</li>
	        }
	    </ul>
	}