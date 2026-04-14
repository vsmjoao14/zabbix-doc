[comment]: # ({373bf889-6fe0d1f1})
# 7 Gauge

[comment]: # ({/373bf889-6fe0d1f1})

[comment]: # ({366d0459-822e017f})
#### Overview

The gauge widget displays the value of a single item as a gauge.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge.png){width="600"}

When configured, the widget can consist of the following elements:

-   Item description (for example, "CPU utilization", "Speed")
-   Item value (for example, "30.70", "19.80")
-   Item value units (for example, "%", "km/h")
-   Gauge scale (for example, "0%/100%", "0/100/180/200")
-   Gauge arc (gauge value arc and gauge thresholds arc)
-   Gauge needle

The widget can be visually fine-tuned using the [advanced configuration](#advanced-configuration) options to create a wide variety of visual styles:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_styles.png){width="600"}

The gauge widget can display only numeric values. Displaying binary values is not supported.

Clicking on the gauge widget leads to a graph for the item.

[comment]: # ({/366d0459-822e017f})

[comment]: # ({147cee22-3aa15745})
#### Configuration

To configure, select *Gauge* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_configuration.png){width="600"}

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Item*|Select the item.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for items.<br>This field is auto-complete, so starting to type the name of an item will offer a dropdown of matching items.<br>Note that you can select only items that return [numeric](/manual/config/items/item#configuration) data.|
|*Min*|Enter the minimum value of the gauge.<br>[Suffixes](/manual/appendix/suffixes) (for example, "1d", "2w", "4K", "8G") are supported. [Value mappings](/manual/config/items/mapping) are supported.|
|*Max*|Enter the maximum value of the gauge.<br>[Suffixes](/manual/appendix/suffixes) (for example, "1d", "2w", "4K", "8G") are supported. [Value mappings](/manual/config/items/mapping) are supported.|
|*Colors*|Select the color from the color picker:<br>**Value arc** - select the gauge value arc color;<br>**Arc background** - select the gauge value arc and gauge thresholds arc background color;<br>**Background** - select the widget background color.<br><br>"D" stands for the default color, which depends on the frontend theme. If [*Thresholds*](#advanced-configuration) are set, the default color for **Value arc** depends on the threshold color. To return to the default color, click the *Use default* button in the color picker.|
|*Show*|Mark the checkbox to display the respective gauge element - description, value, value arc, needle, scale (the minimum and maximum value of the gauge at the beginning and end of the gauge arc). Unmark to hide. At least one element must be selected.<br><br>Note that the gauge needle and scale can be displayed if the gauge value arc or gauge thresholds arc (see [advanced configuration](#advanced-configuration) options) is displayed. Also note that if the gauge needle is displayed, the value is placed under the needle; if the needle is hidden, the value is aligned with the bottom of the gauge arc.|
|*Override host*|Select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Advanced configuration*|Click the *Advanced configuration* label to display [advanced configuration](#advanced-configuration) options. This is also where you'll be able to adjust the gauge elements selected in the *Show* field.|

[comment]: # ({/147cee22-3aa15745})

[comment]: # ({0ace07fa-139a1aaa})
##### Advanced configuration

Advanced configuration options are available in the collapsible *Advanced configuration* section:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_advanced_configuration.png){width="600"}

|   |   |
|--|--------|
|*Angle*|Select the gauge angle (180° or 270°).|
|***Description***|<|
|*Description*|Enter the item description. This description may override the default item name.<br>Multiline descriptions are supported. A combination of text and supported macros is possible.<br>{HOST.\*}, {ITEM.\*}, {INVENTORY.\*} and user macros are supported.|
|*Size*|Enter the font size height for the item description (in percent, relative to the total widget height).|
|*Vertical position*|Select the vertical position of the item description (top or bottom, relative to the gauge arc).|
|*Bold*|Mark the checkbox to display the item description in bold.|
|*Color*|Select the item description color from the color picker.<br>"D" stands for the default color, which depends on the frontend theme. To return to the default color, click the *Use default* button in the color picker.|
|***Value***|<|
|*Decimal places*|Enter the number of decimal places to display with the value.<br>This option affects only items that return [numeric (float)](/manual/config/items/item#configuration) data.|
|*Size*|Enter the font size height for the value (in percent, relative to the gauge arc height).|
|*Bold*|Mark the checkbox to display the value in bold.|
|*Color*|Select the value color from the color picker.<br>"D" stands for the default color, which depends on the frontend theme. To return to the default color, click the *Use default* button in the color picker.|
|***Units***|<|
|*Units*|Mark the checkbox to display units with the item value.<br>If you enter a unit name, it will override the units set in the [item configuration](/manual/config/items/item#configuration).|
|*Size*|Enter the font size height for the item units (in percent, relative to the gauge arc height).|
|*Bold*|Mark the checkbox to display item units in bold.|
|*Position*|Select the position of the item units (above, below, before or after, relative to the item value).<br>This option is ignored for the following [time-related units](/manual/config/items/item#configuration): unixtime, uptime, s.|
|*Color*|Select the item units color from the color picker.<br>"D" stands for the default color, which depends on the frontend theme. To return to the default color, click the *Use default* button in the color picker.|
|***Value arc***|<|
|*Arc size*|Enter the size height of the gauge value arc (in percent, relative to the gauge arc radius).|
|***Needle***|<|
|*Color*|Select the gauge needle color from the color picker.<br>"D" stands for the default color, which depends on the frontend theme. If *Thresholds* are set, the default color for the needle depends on the threshold color. To return to the default color, click the *Use default* button in the color picker.|
|***Scale***|<|
|*Show units*|Mark the checkbox to display units with the minimum and maximum value of the gauge.|
|*Size*|Enter the font size height for the minimum and maximum value of the gauge (in percent, relative to the gauge arc height).|
|*Decimal places*|Enter the number of decimal places to display with the minimum and maximum value of the gauge.<br>This option affects only items that return [numeric (float)](/manual/config/items/item#configuration) data.|
|***Thresholds***|<|
|*Thresholds*|Click *Add* to add a threshold, select a threshold color from the color picker, and specify a numeric value.<br>The thresholds list will be sorted in ascending order when saved.<br>Note that the colors configured as thresholds will be displayed correctly only for numeric items.<br>[Suffixes](/manual/appendix/suffixes) (for example, "1d", "2w", "4K", "8G") are supported. [Value mappings](/manual/config/items/mapping) are supported.|
|*Show labels*|Mark the checkbox to display threshold values as labels on the gauge scale.|
|*Show arc*|Mark the checkbox to display the gauge thresholds arc.|
|*Arc size*|Enter the size height of the gauge thresholds arc (in percent, relative to the gauge arc radius).|

[comment]: # ({/0ace07fa-139a1aaa})

[comment]: # ({ec07930a-c98c271c})

The information displayed by the gauge widget can be downloaded as a *.png* image using the [widget menu](/manual/web_interface/frontend_sections/dashboards#widget_menu):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_download.png){width="600"}

A screenshot of the widget will be saved to the *Downloads* folder.

[comment]: # ({/ec07930a-c98c271c})
