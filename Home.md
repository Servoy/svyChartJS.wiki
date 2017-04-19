Welcome to the svyChartJS wiki!

This wiki provides comprehensive documentation for using the **svyChartJS** web-component, which allows you to display a chart utlizing the Chart.JS library within Servoy's NGClient.

# Getting Started
First import the component using one of the release [binaries](https://github.com/Servoy/svyChartJS/releases) or via Servoy's Web Package Manager.

If you would like to see the component in an example install the included solution, [svyChartJSExample.servoy](https://github.com/Servoy/svyChartJS/releases).

# Example Usage
First add the component to a form by dragging it into the form using the Palette Wizard.  It should be under ChartJS (chart).

If using a custom dataset (non-foundset) you can setup a simple bar chart like so:
```javascript
//your data node object, which requires a type and the datasets.
var data = {
	type: 'bar',
	data: {
		labels: ["January", "February", "March", "April", "May", "June", "July"],
		datasets: [{
			label: "My First dataset",

			// The properties below allow an array to be specified to change the value of the item at the given index
			// String  or array - the bar color
			backgroundColor: "#46BFBD",

			// String or array - bar stroke color
			borderColor: "rgba(220,220,220,1)",

			// Number or array - bar border width
			borderWidth: 1,

			// String or array - fill color when hovered
			hoverBackgroundColor: "#46bf81",

			// String or array - border color when hovered
			hoverBorderColor: "rgba(220,220,220,1)",

			// The actual data
			data: [65, 59, 80, 81, 56, 55, 40]
		}, {
			label: "My Second dataset",
			backgroundColor: "#FF5A5E",
			borderColor: "rgba(220,220,220,1)",
			borderWidth: 1,
			hoverBackgroundColor: "#ff8e90",
			hoverBorderColor: "rgba(220,220,220,1)",
			data: [28, 48, 40, 19, 86, 27, 90]
		}]
	}

};

// your chart options
var options = {

	title: {
		text: 'Combined bar and line charts'
	},
	responsive: false,
	tooltips: {
		mode: 'label'
	},
	elements: {
		line: {
			fill: false
		}
	},
	scales: {
		xAxes: [{
			display: true,
			gridLines: {
				display: false
			},
			labels: {
				show: true
			},
			scaleLabel: {
				display: true,
				labelString: 'First 6 months',
				fontSize: 16
			}
		}],
		yAxes: [{
			type: "linear",
			display: true,
			position: "left",
			id: "y-axis-1",
			gridLines: {
				display: false
			},
			labels: {
				show: true
			},
			scaleLabel: {
				display: true,
				labelString: 'Numbers per month',
				fontSize: 16
			}
		}]
	}
}
//finally setup the data and options
elements.chart.setData(data);
elements.chart.setOptions(options);
```

# API Documentation 

## Method Summary
### drawChart
Force the chart to (re)Draw if for some reason it has not.

### refreshChart
Force the chart to update if it's options were changed.

### setData
Setup the chart's data. (This will automatically redraw the chart)
**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object| data | options object | Required

### setOptions
Setup the chart's options. (This will automatically refresh the chart if it already exists)
**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
Object| option | options object | Required


## Component Properties

Type | Name | Summary | Required
--- |--- | --- | ---
Object | foundset | Using the foundset's data for chart | Optional
String | LegendLabel | Show a default title of chart | Optional
Array<String> | backgroundColor | An array of colors to use for displaying the background of each series | Optional
String | borderColor | Color to use for displaying the chart's border | Optional
String | borderWidth | Border width of an data value | Optional
String | hoverBackgroundColor | Background color of hovered selection | Optional
String | hoverBorderColor | Border color of hovered selection | Optional
String | hoverBorderWidth | Border width of an data value of hovered selection | Optional
String | styleClass | Style class of the component's wrapper | Optional
