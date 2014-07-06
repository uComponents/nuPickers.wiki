# Rendering nuPickers with Razor

All nuPickers return a "Picker" object. Picker has a property "PickedKeys" which is a `IEnumerable<string>` this  collection will always contain the values (id's etc) of the picked items.

## Rendering the nuPicker Keys

### Strongly Typed IPublishedContent Model Example

    @{
        var pickedItems = Model.Content.GetPropertyValue<Picker>("myNuPickerPropetyAlias");
        <ul>
            @foreach (var item in pickedItems.PickedKeys)
            {
                <li>@item</li>
            }
        </ul>
    }


