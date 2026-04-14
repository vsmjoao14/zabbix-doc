[comment]: # ({174ba750-168e8cde})
# 20 Pie chart

[comment]: # ({/174ba750-168e8cde})

[comment]: # ({acdada8d-5cc3e4a5})
#### Overview

The pie chart widget allows to display values of selected items as a **pie** or **doughnut** chart.

|  |
|-|
|![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_chart.png){width="400"}<br>Pie chart.|
|![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/doughnut_chart.png){width="400"}<br>Doughnut chart.|

On mouseover, the focused sector enlarges outwards and the legend for this sector is displayed.
Clicking on the focused sector makes the pop-out effect permanent, until closed with "x".

The charts are drawn using a vector image drawing technique.

[comment]: # ({/acdada8d-5cc3e4a5})

[comment]: # ({eff3502a-93b70ac4})
#### Configuration

To configure, select *Pie chart* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_dataset.png){width="600"}

[comment]: # ({/eff3502a-93b70ac4})

[comment]: # ({7942e4f5-013fdb30})
#### Data set

The **Data set** tab allows selecting data for the pie chart by adding data sets.
Two types of data sets can be added:

-   *Item patterns* - data from matching items is displayed. The chart is drawn using different shades of single color for each item.
-   *Item list* - data from selected items is displayed. The chart is drawn using different colors for each item.

By default, an *Item patterns* data set is added.

|   |   |   |
|-|----------|----------------------------------------|
|*Data set*|<|For **Item patterns** data set:<br>Select or enter host and item patterns; data of items that match the entered patterns will be displayed on the pie chart; up to 50 items may be displayed.<br>Wildcard patterns may be used for selection (for example, `*` will return results that match zero or more characters).<br>To specify a wildcard pattern, enter the string manually and press *Enter*.<br>The wildcard symbol is always interpreted, so it is not possible to add, for example, an item named *item\** individually if there are other matching items (for example, *item2*, *item3*).<br>Specifying host and item patterns is mandatory for "Item patterns" data sets.<br>See also: [Data set configuration details](#data-set-configuration-details).<br><br>For **Item list** data set:<br>Select items for the pie chart by clicking on the *Add item* button.<br>The *Type* dropdown after the item name allows to select the display type for each item:<br>**Normal** - item value is represented proportionally on the pie chart (default);<br>**Total** - item value takes up the whole pie chart. Note that only one "Total" item can exist per pie chart, and it will be placed first on the pie chart legend. If an item is set to "Total", the *Data set aggregation* parameter (see below) will be disabled and set to "not used".<br>Since Zabbix 7.0.1, you may also select compatible widgets as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) for items by clicking on the *Add widget* button. The same options apply to widgets as to individual items.<br>Specifying items or widgets is mandatory for "Item list" data sets.<br>See also: [Data set configuration details](#data-set-configuration-details).<br><br>Note that only numeric item types are allowed.<br><br>When configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards), the parameter for specifying host patterns is not available, and the parameter for specifying an item list allows to select only the [items configured on the template](/manual/config/templates/template#adding-items-triggers-graphs).|
| |*Aggregation function*|Specify which aggregation function to use for each item in the data set within the selected [*Time period*](#time-period):<br>**min** - display the smallest value;<br>**max** - display the largest value;<br>**avg** - display the average value;<br>**sum** - display the sum of values;<br>**count** - display the count of values;<br>**first** - display the first value;<br>**last** - display the last value (default).<br><br>Aggregation allows to display an aggregated value for the chosen interval (5 minutes, an hour, a day).<br>Only numeric data can be displayed for *min*, *max*, *avg* and *sum*. For *count*, non-numeric data will be changed to numeric.|
|^|*Data set aggregation*|Specify which aggregation function to use for the whole data set:<br>**not used** - no aggregation, items are displayed separately (default);<br>**min** - display the smallest value;<br>**max** - display the largest value;<br>**avg** - display the average value;<br>**sum** - display the sum of values;<br>**count** - display the count of values.<br><br>Aggregation allows to display an aggregated value for the interval (5 minutes, an hour, a day) selected in the *Time period* tab or used for the whole dashboard.|
|^|*Data set label*|Specify a custom label for the data set.<br>The label is displayed in the data set configuration and the pie chart legend (for aggregated data sets).<br>All data sets are numbered including those with a specified *Data set label*. If no label is specified, the data set will be labeled automatically according to its number (e.g. "Data set #2", "Data set #3", etc.). Data set numbering is recalculated after reordering/dragging data sets.<br>Data set labels that are too long will be shortened to fit where displayed (e.g. "Number of proc...").|

[comment]: # ({/7942e4f5-013fdb30})

[comment]: # ({d474b9fd-b4dbf802})
##### Data set configuration details

Existing data sets are displayed in a list. You can rearrange, expand/collapse, change colors, and clone these data sets.

For more information, see data set configuration details in the [*Graph*](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set-configuration-details) widget.
These details also apply to the *Pie chart* widget.

[comment]: # ({/d474b9fd-b4dbf802})

[comment]: # ({63ea7ac0-1febaa4b})
#### Displaying options

The **Displaying options** tab allows to define history data selection and visualization options for the pie chart:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_displaying_options.png){width="600"}

|   |   |   |   |
|-|-|----------|----------------------------------------|
|*History data selection*|<|<|Select the data source:<br>**Auto** - data are sourced according to the classic [algorithm](/manual/config/visualization/graphs/simple#generating_from_historytrends) (default);<br>**History** - data from history;<br>**Trends** - data from trends.|
|*Draw*|<|<|Select the visualization style of the pie chart:<br>**Pie** - a full pie (sectors take up 100% of the radius);<br>**Doughnut** - a pie with empty circle in the middle (sectors use up to 50% of radius).|
|*Space between sectors*|<|<|Select the space size (in units of 0-10) between sectors (default is "1").|
|*Merge sectors smaller than N%*|<|<|Mark the checkbox to merge sectors smaller than the N%.<br>If enabled, select the color for the merged sectors and the percentage threshold (N) for merging small sectors.|
|*Draw style: **Doughnut*** |<|<|<|
| |*Width*|<|Select the doughnut width: 20, 30, 40 or 50% (default) of the radius.|
|^|*Stroke width*|<|Select the width of the doughnut sector border (0-10).<br>Supported since Zabbix 7.0.1.|
|^|*Show total value*|<|Mark the checkbox to show the total value in the middle of the doughnut chart.|
|^| |*Size*|Select the size option for the total value:<br>**Auto** - the text is sized automatically to fit the doughnut middle readably;<br>**Custom** - specify the text size as height percentage from the total widget height.|
|^|^|*Decimal places*|Specify the number of decimal places for the total value (0-6).|
|^|^|*Units*|Specify the units for the total value.|
|^|^|*Bold*|Mark the checkbox to display the total value in bold.|
|^|^|*Color*|Select the color for the total value.|

[comment]: # ({/63ea7ac0-1febaa4b})

[comment]: # ({852a0887-dbd84beb})
#### Time period

The **Time period** tab allows to set a custom time period for the aggregation settings of the pie chart:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_time_period.png){width="600"}

|   |   |
|--|--------|
|*Time period*|Select the [data source](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) for the time period:<br>**Dashboard** - set the *Time period* selector as the data source;<br>**Widget** - set a compatible widget specified in the *Widget* parameter as the data source;<br>**Custom** - set the time period specified in the *From* and *To* parameters as the data source; if set, a clock icon will be displayed in the top right corner of the widget, indicating the set time on mouseover.|
|*Widget*|Enter or select a compatible widget (*Graph*, *Graph (classic)*, *Graph prototype*) as the data source for the time period.<br>This parameter is available if *Time period* is set to "Widget".|
|*From*|Enter or select the start of the time period.<br>[Relative time syntax](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) is supported.<br>This parameter is available if *Time period* is set to "Custom".|
|*To*|Enter or select the end of the time period.<br>[Relative time syntax](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) is supported.<br>This parameter is available if *Time period* is set to "Custom".|

[comment]: # ({/852a0887-dbd84beb})

[comment]: # ({dae145c8-5d3f87b1})
#### Legend

The **Legend** tab allows to customize the pie chart legend:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_legend.png){width="600"}

|   |   |
|--|--------|
|*Show legend*|Unmark this checkbox to hide the legend on the pie chart (marked by default).|
|*Show value*|Mark this checkbox to show the value of the item in the legend.|
|*Show aggregation function*|Mark this checkbox to show the aggregation function in the legend.|
|*Rows*|Select the display mode for legend rows:<br>**Fixed** - the number of rows displayed is determined by the *Number of rows* parameter value;<br>**Variable** - the number of rows displayed is determined by the amount of configured items while not exceeding the *Maximum number of rows* parameter value.|
|*Number of rows/*<br>*Maximum number of rows*|If *Rows* is set to "Fixed", set the number of legend rows to be displayed (1-10).<br>If *Rows* is set to "Variable", set the maximum number of legend rows to be displayed (1-10).|
|*Number of columns*|Set the number of legend columns to be displayed (1-4).<br>This parameter is available if *Show value* is unmarked.|

[comment]: # ({/dae145c8-5d3f87b1})

[comment]: # ({7e378735-78868e0a})

The information displayed by the pie chart widget can be downloaded as a *.png* image using the [widget menu](/manual/web_interface/frontend_sections/dashboards#widget_menu).

A screenshot of the widget will be saved to the *Downloads* folder.

[comment]: # ({/7e378735-78868e0a})
