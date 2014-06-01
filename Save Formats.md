All Pickers can be configured with a Save Format to determine how the selected items are stored:

[[Images/SaveFormatConfig.png]]

## CSV
`"keyValue1, keyValue2, ..."`

## JSON
```
[
  { 
    'key' : 'keyValue1', 
    'label' : 'labelValue1'
  },
  { 
    'key' : 'keyValue2', 
    'label' : 'labelValue2'
  },
  ...
]
```

## XML
```
<PickedOptions>

  <PickedOption Key="keyValue1">
    <!CDATA[labelValue1]]>
  </PickedOption>

  <PickedOption Key="keyValue2">
    <!CDATA[labelValue2]]>
  </PickedOption>

  ...
</PickedOptions>
```
