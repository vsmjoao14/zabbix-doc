[comment]: # ({d8592bb6-118a3e1f})
# 12 Honeycomb

[comment]: # ({/d8592bb6-118a3e1f})

[comment]: # ({9bb36397-d207f6a0})
#### Overview

The honeycomb widget offers a dynamic overview of the monitored network infrastructure and resources, where host groups, such as virtual machines and network devices, along with their respective items, are visually represented as interactive hexagonal cells.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb.png){width="450"}

The widget can be visually fine-tuned using the [advanced configuration](#advanced-configuration) options to create a wide variety of visual styles.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_styles.png){width="450"}

On mouseover, the focused honeycomb cell enlarges for improved visibility.
Clicking a cell highlights its border until another cell is selected.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_mouseover.png){width="450"}

The number of displayed honeycomb cells is constrained by the widget's size and the minimum cell size (32 pixels).
If all cells cannot fit within the widget, an ellipsis is shown as the final cell.

The widget can be resized to fit more cells.
On resize, the honeycomb cell size and positioning are dynamically adjusted.
Each row in the honeycomb will maintain an equal cell count, except for the last row if the total cell count is not divisible by the row's cell count.

[comment]: # ({/9bb36397-d207f6a0})

[comment]: # ({a69bbaba-252a1a1b})
#### Configuration

To configure, select *Honeycomb* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_configuration.png){width="600"}

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Host groups*|Select host groups.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for host groups.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>Selecting a parent host group implicitly selects all nested host groups; if no host groups are selected, the widget will display all host groups containing hosts with items matching the selected *Item pattern* (see below).<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Select hosts.<br>Alternatively, select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This field is auto-complete, so starting to type the name of a host will offer a dropdown of matching hosts.<br>If no hosts are selected, the widget will display all hosts with items matching the selected *Item pattern* (see below).<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Host tags*|Specify tags to limit the number of hosts displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set.<br>Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Item patterns*|Enter item patterns or select existing items as item patterns. Data of items that match the entered or selected patterns will be displayed on the honeycomb. The *Item patterns* parameter is mandatory.<br><br>Wildcard patterns may be used for selection (for example, `*` will return items that match zero or more characters; `Zabbix*` will return items that start with "Zabbix").<br>To specify a wildcard pattern, enter the string manually and press *Enter*. When you start typing, a dropdown list will show matching items limited to those belonging to selected *Hosts* or hosts within selected *Host groups*, if any. The wildcard symbol is always interpreted, therefore, it is not possible to add, for example, an item named *item\** individually, if there are other matching items (e.g., item2, item3).<br><br>When configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards), this parameter allows selecting only [items configured on the template](/manual/config/templates/template#adding-items-triggers-graphs).|
|*Item tags*|Specify tags to limit the number of items displayed in the widget. For more information, see *Host tags* above.|
|*Show hosts in maintenance*|Mark this checkbox to display hosts in maintenance (in this case, maintenance icon will be shown next to the host name).<br>This parameter is labeled *Show data in maintenance* when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Show*|Mark this checkbox to display the respective honeycomb cell element - primary label, secondary label.<br>At least one element must be selected.|
|*Advanced configuration*|Click the *Advanced configuration* label to display [advanced configuration](#advanced-configuration) options.|

[comment]: # ({/a69bbaba-252a1a1b})

[comment]: # ({de9f5713-0c7729e9})
##### Advanced configuration

Advanced configuration options are available in the collapsible *Advanced configuration* section and only for elements selected in the *Show* field (see above) and the background color or thresholds for honeycomb cells.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_advanced_configuration.png){width="600"}

|   |   |
|--|--------|
|***Primary/Secondary label***|<|
|*Type*|Select the label type:<br>**Text** - the label will display the text specified in the *Text* parameter;<br>**Value** - the label will display the item value with decimal places as specified in the *Decimal places* parameter.|
|*Text*|Enter the label text. This text may override the default item name.<br>Multiline text is supported. A combination of text and [supported macros](/manual/appendix/macros/supported_by_location) is possible.<br>{HOST.\*}, {ITEM.\*}, {INVENTORY.\*}, and [user macros](/manual/appendix/macros/supported_by_location_user#other-locations) are supported.<br>Honeycomb cells are ordered alphabetically by host name, and, within each host, by item name.<br>This parameter is available if *Type* is set to "Text".|
|*Decimal places*|Enter the number of decimal places to display with the value.<br>This parameter is available if *Type* is set to "Value", and affects only items that return [numeric (float)](/manual/config/items/item#configuration) data.|
|*Size*|Select the label size:<br>**Auto** - use automatically adjusted label size;<br>**Custom** - enter a custom label size (in percent, relative to the honeycomb cell size).<br>Note that labels that do not fit the honeycomb cell size are truncated.|
|*Bold*|Mark the checkbox to display item units in bold.|
|*Color*|Select the item units color from the color picker.<br>"D" stands for the default color, which depends on the frontend theme. To return to the default color, click the *Use default* button in the color picker.|
|***Units***|<|
|*Units*|Mark the checkbox to display units with the item value.<br>If you enter a unit name, it will override the units set in the [item configuration](/manual/config/items/item#configuration).<br>This parameter is available if *Type* is set to "Text".|
|*Position*|Select the position of the item units (before or after the item value).<br>This parameter is ignored for the following [time-related units](/manual/config/items/item#configuration): unixtime, uptime, s.<br>This parameter is available if *Type* is set to "Text".|
|***Background color***|<|
|*Background color*|Select the honeycomb cells background color from the color picker.<br>"D" stands for the default color, which depends on the frontend theme. To return to the default color, click the *Use default* button in the color picker.|
|***Thresholds***|<|
|*Color interpolation*|Mark the checkbox to enable smooth transitioning between threshold colors for honeycomb cells.<br>This parameter is available if two or more thresholds are set.|
|*Threshold*|Click *Add* to add a threshold, select a threshold color from the color picker, and specify a numeric value.<br>The thresholds list will be sorted in ascending order when saved.<br>Note that the colors configured as thresholds will be displayed correctly only for numeric items.<br>[Suffixes](/manual/appendix/suffixes) (for example, "1d", "2w", "4K", "8G") are supported. [Value mappings](/manual/config/items/mapping) are supported.|

[comment]: # ({/de9f5713-0c7729e9})

[comment]: # ({7fd6bba5-cfae3e46})

The information displayed by the honeycomb widget can be downloaded as a *.png* image using the [widget menu](/manual/web_interface/frontend_sections/dashboards#widget_menu):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_download.png){width="600"}

A screenshot of the widget will be saved to the *Downloads* folder.

[comment]: # ({/7fd6bba5-cfae3e46})
