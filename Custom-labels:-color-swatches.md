## Example with custom labels for color swatches

This example will demonstrate how to use custom labels to present a styled version of color swatches for the editor instead of just a list of radio buttons.

#### Step 1 - Create a Macro:

![Macro Properties](http://dev.bjarnefyrstenborg.dk/nuPickers_ColorSwatches/macro_properties.png)

#### Step 2 - Specify any Parameters that will be used:

![Macro Parameters](http://dev.bjarnefyrstenborg.dk/nuPickers_ColorSwatches/macro_parameters.png)

#### Step 3 - Macro code:

We request the macro parameter _key_ which in this case is validated against the node id of content nodes.
```
@inherits Umbraco.Web.Macros.PartialViewMacroPage
@{
    IPublishedContent content = Umbraco.TypedContent(Model.MacroParameters["key"]);
    if (content != null)
    {
		int value = content.Id;
		string colorName = "";
		string leftColor = "";
		string rightColor = "";

		switch(value)
		{
			case 1114:
				colorName = "Blue Jeans";
				leftColor = "#5D9CEC";
				rightColor = "#4A89DC";
				break;
			case 1115:
				colorName = "Aqua";
				leftColor = "#5D9CEC";
				rightColor = "#4A89DC";
				break;
			case 1120: 
				colorName = "Mint";
				leftColor = "#4FC1E9";
				rightColor  = "#3BAFDA";
				break;
			case 1121:
				colorName = "Grass";
				leftColor = "#A0D468";
				rightColor = "#8CC152";
				break;
			case 1126:
				colorName = "Sunflower";
				leftColor = "#FFCE54";
				rightColor = "#F6BB42";
				break;
			case 1127:
				colorName = "Bittersweet";
				leftColor = "#FC6E51";
				rightColor = "#E9573F";
				break;
			case 1129:
				colorName = "Grapefruit";
				leftColor = "#ED5565";
				rightColor = "#DA4453";
				break;
			case 1133:
				colorName = "Lavender";
				leftColor = "#AC92EC";
				rightColor = "#967ADC";
				break;
			case 1135:
				colorName = "Coffee";
				leftColor = "#9E9768";
				rightColor = "#736C3F";
				break;
			case 1293:
				colorName = "Light Gray";
				leftColor = "#F5F7FA";
				rightColor = "#E6E9ED";
				break;
			case 1294:
				colorName = "Medium Gray";
				leftColor = "#CCD1D9";
				rightColor = "#AAB2BD";
				break;
			case 1295:
				colorName = "Dark Gray";
				leftColor = "#656D78";
				rightColor = "#434A54";
				break;
		}

		<span class="scheme-name">@colorName</span>
		<div class="color-swatches">
			<div class="swatches">
				<div class="clearfix">
					<div class="pull-left light" style="background-color:@leftColor"></div>
					<div class="pull-right dark" style="background-color:@rightColor"></div>
				</div>
			</div>
		</div>
    }
	
	<style>
		span.scheme-name { font-size: 13px; }
		.color-swatches .swatches {
			margin-top: 5px;
			margin-bottom: 10px;
			-webkit-border-radius: 4px;
			-moz-border-radius: 4px;
			border-radius: 4px;
			background-color: #FFF;
			width: 120px; /* 100% */
			box-shadow: 0 1px 2px rgba(0,0,0,.2);
		}
		.color-swatches .light {
			-webkit-border-radius: 4px 0 0 4px;
			-moz-border-radius: 4px 0 0 4px;
			border-radius: 4px 0 0 4px;
		}
		.color-swatches .dark {
			-webkit-border-radius: 0 4px 4px 0;
			-moz-border-radius: 0 4px 4px 0;
			border-radius: 0 4px 4px 0;
		}
		.color-swatches .dark, .color-swatches .light {
			width: 50%;
			height: 50px;
		}
	
		.pull-left {
			float: left!important;
		}
		.pull-right {
			float: right!important;
		}
	
		.color-swatches .clearfix:after {
			clear: both;
			display: table;
			content: ' ';
		}
		.color-swatches :after, .color-swatches :before {
			-webkit-box-sizing: border-box;
			-moz-box-sizing: border-box;
			box-sizing: border-box;
		}
	</style>
}
```

#### Step 4 - Create a Datatype and set the custom label:
* Property editor: (nuPickers: Xml RadioButton)
* Xml Data: Content
* XPath: //*[name() = 'Color']
* Key XPath: @id
* Label Xpath: @nodeName
* Custom Label: Color Swatches

In this demo the project fetch data from content nodes with a document type with alias _Color_ and use the node id as key (matching each "case" in the macro code). You can of course use another nuPickers property editor and fetch data in a another way.

## Final result

![Color Swatches](http://dev.bjarnefyrstenborg.dk/nuPickers_ColorSwatches/color_swatches.png)