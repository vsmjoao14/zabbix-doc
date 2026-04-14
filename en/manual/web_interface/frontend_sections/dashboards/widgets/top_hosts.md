[comment]: # ({95e690e3-11ceac39})
# 26 Top hosts

[comment]: # ({/95e690e3-11ceac39})

[comment]: # ({fe1e600b-00820133})
#### Overview

This widget provides a way to create custom tables for displaying the data situation, 
allowing to display *Top N*-like reports and progress-bar reports useful for capacity planning. 

The maximum number of hosts that can be displayed is 1000 (100 before Zabbix 7.0.6).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts.png){width="600"}

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts2.png){width="600"}

[comment]: # ({/fe1e600b-00820133})

[comment]: # ({952bb455-1a44cc5c})
#### Configuration

To configure, select *Top hosts* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts.1.png){width="600"}

[comment]: # ({/952bb455-1a44cc5c})

[comment]: # ({90aa5f46-de161855})
In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Host groups*|Select host groups to display in the widget.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for host groups.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Select hosts to display in the widget.<br>Alternatively, select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This field is auto-complete, so starting to type the name of a host will offer a dropdown of matching hosts.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Host tags*|Specify tags to limit the number of hosts displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set. Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Show hosts in maintenance*|Mark this checkbox for hosts in maintenance to be displayed as well (in this case, maintenance icon will be shown next to the host name). Unmarked by default.|
|*Columns*|Add data [columns](#column-configuration) to display.<br>The column order determines their display from left to right.<br>Columns can be reordered by dragging up and down by the handle before the column name.|
|*Order by*|Specify the column from the defined *Columns* list to use for *Top N* or *Bottom N* ordering.|
|*Order*|Specify the ordering of rows:<br>**Top N** - in descending order according to the *Order by* aggregated value;<br>**Bottom N** - in ascending order according to the *Order by* aggregated value.|
|*Host limit*|Number of host rows to be shown (1-1000; 1-100 before Zabbix 7.0.6).<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/90aa5f46-de161855})

[comment]: # ({5013aa3c-54c7e604})
##### Column configuration

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts.2.png){width="600"}

[comment]: # ({/5013aa3c-54c7e604})

[comment]: # ({d886dabc-ded10671})
Common column parameters:

|   |   |
|--|--------|
|*Name*|Name of the column.|
|*Data*|Data type to display in the column:<br>**Item value** - value of the specified item;<br>**Host name** - name of the host;<br>**Text** - static text string.|
|*Base color*|Background color of the column; fill color if *Item value* data is displayed as bar/indicators.<br>For *Item value* data the default color can be overridden by custom color, if the item value is over one of the specified thresholds.|

[comment]: # ({/d886dabc-ded10671})

[comment]: # ({bb2cab57-c994be1c})
Specific parameters for item value columns:

|   |   |
|--|--------|
|*Item*|Select an item; its name is used to match and display items with the same name on all selected hosts. If a host has multiple such items, the widget displays the item whose key is first alphabetically (e.g., *CPU utilization* with key `proc.cpu.util` instead of `system.cpu.util`).<br>When configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards), only [items configured on the template](/manual/config/templates/template#adding-items-triggers-graphs) can be selected.<br>Selecting items with binary values is not supported.|
|*Display*|Define how the value should be displayed:<br>**As is** - as regular text;<br>**Bar** - as solid, color-filled bar;<br>**Indicators** - as segmented, color-filled bar.<br><br>Note that only numeric items can be displayed in this column if this setting is not "as is".|
|*Min*|Minimum value for bar/indicators.|
|*Max*|Maximum value for bar/indicators.|
|*Thresholds*|Specify threshold values when the background/fill color should change.<br>The list will be sorted in ascending order when saved.<br>Note that only numeric items can be displayed in this column if thresholds are used.|
|*Decimal places*|Specify how many decimal places will be displayed with the value.<br>This setting applies only to numeric data.|
|*Aggregation function*|Specify which aggregation function to use within the selected *Time period*:<br>**min** - display the smallest value;<br>**max** - display the largest value;<br>**avg** - display the average value;<br>**count** - display the count of values;<br>**sum** - display the sum of values;<br>**first** - display the first value;<br>**last** - display the last value.<br>If **not used** is selected, the most recent value is displayed (no aggregation).<br><br>Aggregation allows to display an aggregated value for the chosen interval (5 minutes, an hour, a day), instead of the most recent value.<br>Only numeric data can be displayed for *min*, *max*, *avg* and *sum*. For *count*, non-numeric data will be changed to numeric.|
|*Time period*|Specify the time period to use for aggregating values:<br>**Dashboard** - use time period of the dashboard;<br>**Widget** - use time period of the specified widget;<br>**Custom** - use a custom time period.<br>This parameter will not be displayed if *Aggregation function* is set to "not used". |
|*Widget*|Select the widget.<br>This parameter will only be displayed if *Time period* is set to "Widget".|
|*From*|Select the time period from (default value `now-1h`). See [relative time syntax](/manual/web_interface/time_period_selector).<br>This parameter will only be displayed if *Time period* is set to "Custom".|
|*To*|Select the time period to (default value `now`). See [relative time syntax](/manual/web_interface/time_period_selector).<br>This parameter will only be displayed if *Time period* is set to "Custom".|
|*History data*|Take data from history or trends:<br>**Auto** - automatic selection;<br>**History** - take history data;<br>**Trends** - take trend data.<br>This setting applies only to numeric data. Non-numeric data will always be taken from history.|

[comment]: # ({/bb2cab57-c994be1c})

[comment]: # ({8451ec79-b7e22215})
Specific parameters for text columns:

|   |   |
|--|--------|
|*Text*|Enter the string to display.<br>May contain host and inventory [macros](/manual/appendix/macros/supported_by_location).|

[comment]: # ({/8451ec79-b7e22215})
