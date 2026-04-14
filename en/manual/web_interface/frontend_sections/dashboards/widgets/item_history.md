[comment]: # ({4e11e4b7-6d59940f})
# 15 Item history

[comment]: # ({/4e11e4b7-6d59940f})

[comment]: # ({1e1f7a1d-ab829a33})
#### Overview

The item history widget displays the latest data for various item types (numeric, character, log, text, and binary) in a table format.
It can also show progress bars, images for binary data types (useful for [browser items](/manual/config/items/itemtypes/browser)), and highlight values (useful for [log file monitoring](/manual/config/items/itemtypes/log_items)).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history.png){width="600"}

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_binary.png){width="600"}

Up to 1000 records can be displayed (100 before Zabbix 7.0.6).

[comment]: # ({/1e1f7a1d-ab829a33})

[comment]: # ({c8822124-8de20ecd})
#### Configuration

To configure, select *Item history* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_configuration.png){width="600"}

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Layout*|Select the layout option for item columns:<br>**Horizontal** - items will be displayed horizontally, values vertically;<br>**Vertical** - items will be displayed vertically, values horizontally.|
|*Columns*|Add data [columns](#column-configuration) to display.<br>The order of columns determines their display order.<br>Columns can be reordered by dragging them up or down by the handle before the column name.|
|*Show lines*|Specify the number of item value lines to display.|
|*Override host*|Select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Advanced configuration*|Click the *Advanced configuration* label to display [advanced configuration](#advanced-configuration) options.|

[comment]: # ({/c8822124-8de20ecd})

[comment]: # ({51b3d0c0-8a3203dd})
#### Column configuration

To configure columns, click *Add* in the *Columns* parameter:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_column_configuration.png){width="600"}

[comment]: # ({/51b3d0c0-8a3203dd})

[comment]: # ({ae2663fd-9ab0914d})
Common column parameters:

|   |   |
|--|--------|
|*Name*|Enter the name of the column.<br>If left empty, the item name from the *Item* parameter is used.|
|*Item*|Select the item.<br>Note that column configuration parameters vary based on the information type of the selected item; for more information, see individual parameters below.<br>When configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards), only [items configured on the template](/manual/config/templates/template#adding-items-triggers-graphs) can be selected.|
|*Base color*|Select the column's background color or fill color if *Display* is set to "Bar" or "Indicators".<br>Note that the base color can be overridden by threshold or highlight colors.|

[comment]: # ({/ae2663fd-9ab0914d})

[comment]: # ({393bf618-0521f419})
Column parameters specific to numeric type items:

|   |   |
|--|--------|
|*Display*|Select how the item value should be displayed:<br>**As is** - as regular text;<br>**Bar** - as solid, color-filled bar;<br>**Indicators** - as segmented, color-filled bar.|
|*Min*|Enter the minimum value for bar/indicators.<br>If left empty, the widget will use the minimum value of the item.<br>This parameter is available only when *Display* is set to "Bar" or "Indicators".|
|*Max*|Enter the maximum value for bar/indicators.<br>If left empty, the widget will use the maximum value of the item.<br>This parameter is available only when *Display* is set to "Bar" or "Indicators".|
|*Thresholds*|Click *Add* to add a threshold, select a threshold color from the color picker, and specify a numeric value.<br>The thresholds list will be sorted in ascending order when saved.<br>[Suffixes](/manual/appendix/suffixes) (for example, "1d", "2w", "4K", "8G") are supported. [Value mappings](/manual/config/items/mapping) are supported.|
|*History data*|Select whether to take data from history or trends:<br>**Auto** - automatic selection;<br>**History** - take history data;<br>**Trends** - take trend data.|

[comment]: # ({/393bf618-0521f419})

[comment]: # ({6017d3b5-ff149e25})
Column parameters specific to character, text, and log type items:

|   |   |
|--|--------|
|*Highlights*|Click *Add* to add a highlight, select a highlight color from the color picker, and specify a regular expression.<br>The selected color will be used as the background color for item values where the specified regular expression matches the text.|
|*Display*|Select how the item value should be displayed:<br>**As is** - exactly as received. Line breaks are preserved (since Zabbix 7.0.5) if the value contains line returns. Word wrapping is applied if *Layout* is set to "Vertical" and more than one column is configured;<br>**HTML** - as HTML-formatted text;<br>**Single line** - as a single line, truncated to a specified length (1-500 characters).<br>Hovering or clicking on the truncated value opens a pop-up with the full value.|
|*Use monospace font*|Mark this checkbox to display the item value in monospace font (unmarked by default).|
|*Display local time*|Mark this checkbox to display local time instead of timestamp in the timestamp column.<br>Note that the *Show timestamp* checkbox in [advanced configuration](#advanced-configuration) must also be marked.<br>This parameter is available only for log type items.|

[comment]: # ({/6017d3b5-ff149e25})

[comment]: # ({cbca6e24-1e4e4d50})
Column parameters specific to binary type items:

|   |   |
|--|--------|
|*Show thumbnail*|Mark this checkbox to display a thumbnail for image binaries or a "Show" option for non-image binaries.<br>Unmark this checkbox to display a "Show" option for all binary item values.<br>Hovering or clicking the "Show" option opens a pop-up window with the item value (image or Base64 string).<br>If the item value is an empty string, the "Show" option is displayed; hovering or clicking it opens a pop-up containing "Empty string".|

[comment]: # ({/cbca6e24-1e4e4d50})

[comment]: # ({bc1cbb20-7457f7ce})
#### Advanced configuration

Advanced configuration options are available in the collapsible *Advanced configuration* section:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_advanced_configuration.png)

|   |   |
|--|--------|
|*New values*|Select where new item values should be added:<br>**Top** - at the top of columns;<br>**Bottom** - at the bottom of columns.|
|*Show timestamp*|Mark this checkbox to display the timestamp column (unmarked by default).|
|*Show column header*|Select the column header orientation:<br>**Off** - hide the header;<br>**Horizontal** - display the header horizontally;<br>**Vertical** - display the header vertically.|
|[*Time period*](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters)|Select the data source for the time period:<br>**Dashboard** - set the [*Time period* selector](/manual/web_interface/time_period_selector) as the data source;<br>**Widget** - set a compatible widget specified in the *Widget* parameter as the data source;<br>**Custom** - set the time period specified in the *From* and *To* parameters as the data source; if set, a clock icon will be displayed in the top right corner of the widget, indicating the set time on mouseover.|
|*Widget*|Enter or select a compatible widget (*Graph*, *Graph (classic)*, *Graph prototype*) as the data source for the time period.<br>This parameter is available if *Time period* is set to "Widget".|
|*From*|Enter or select the start of the time period.<br>[Relative time syntax](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) is supported.<br>This parameter is available if *Time period* is set to "Custom".|
|*To*|Enter or select the end of the time period.<br>[Relative time syntax](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) is supported.<br>This parameter is available if *Time period* is set to "Custom".|

[comment]: # ({/bc1cbb20-7457f7ce})
