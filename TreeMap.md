# Example Usage
```javascript
var data = {
		type: 'treemap',
		data: {
			labels: ["Red",
			"Green",
			"Yellow"],
			datasets: [{
				label: 'Basic treemap',
	            tree: [6,6,5,4,3,2,2,1],
	            fontColor: '#000',
	            fontFamily: 'serif',
	            fontSize: 12,
	            fontStyle: 'normal',
				backgroundColor: {
					isFunction: true,
					params: ['ctx'],
					expression: "if(ctx.dataset.data[ctx.dataIndex]) {var value = ctx.dataset.data[ctx.dataIndex].v;}else{alpha = 1;}; var alpha = (value + 3) / 10; return Color('blue').alpha(alpha).rgbString();"
				}
			}]
		}
	}

	var options = {
		legend: {
			display: false
		},
		title: {
			display: true,
			text: 'Treemap Chart'
		},
		tooltips: {
			callbacks: {
				label: {
					isFunction: true,
					params: ['tooltipItem', 'data'],
					expression: "return data.datasets[0].data[tooltipItem.index]['s'];"
				}
			}
		}
	}
	
//Initialize the chart by using setData
elements.chart.setData(data);
elements.chart.setOptions(options);
```