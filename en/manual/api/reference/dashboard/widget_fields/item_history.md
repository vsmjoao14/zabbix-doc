[comment]: # ({4e11e4b7-bbb6540e})
# 15 Item history

[comment]: # ({/4e11e4b7-bbb6540e})

[comment]: # ({6868fb39-b916bac0})
### Description

These parameters and the possible property values for the respective dashboard widget field objects allow to configure the [*Item history*](/manual/web_interface/frontend_sections/dashboards/widgets/item_history) widget in `dashboard.create` and `dashboard.update` methods.

::: noteimportant
Widget `fields` properties are not validated during the creation or update of a dashboard.
This allows users to modify [built-in widgets](/manual/web_interface/frontend_sections/dashboards/widgets) and create [custom widgets](/devel/modules/tutorials/widget), but also introduces the risk of creating or updating widgets incorrectly.
To ensure the successful creation or update of the *Item history* widget, please refer to the parameter behavior outlined in the tables below.
:::

[comment]: # ({/6868fb39-b916bac0})

[comment]: # ({4e991867-4dc66e0f})
### Parameters

The following parameters are supported for the *Item history* widget.

|Parameter|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-----|-|-----|-------------------|
|*Refresh interval*|0|rf_rate|0 - No refresh;<br>10 - 10 seconds;<br>30 - 30 seconds;<br>60 - *(default)* 1 minute;<br>120 - 2 minutes;<br>600 - 10 minutes;<br>900 - 15 minutes.|
|*Layout*|0|layout|0 - *(default)* Horizontal;<br>1 - Vertical.|
|*Columns* (see [below](#columns))|<|<|<|
|*Show lines*|0|show_lines|Possible values range from 1-100.<br><br>Default: 25.|
|*Override host*|1|override_hostid.\_reference|`ABCDE._hostid` - set a [compatible widget](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (with its *Reference* parameter set to "`ABCDE`") as the data source for hosts;<br>`DASHBOARD._hostid` - set the dashboard [*Host* selector](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) as the data source for hosts.<br><br>This parameter is not supported if configuring the widget on a [template dashboard](/manual/api/reference/templatedashboard/object).|
|*Advanced configuration* (see [below](#advanced-configuration))|<|<|<|
|*Reference*|1|reference|Any string value consisting of 5 characters (e.g., `ABCDE` or `JBPNL`). This value must be unique within the dashboard to which the widget belongs.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *required*|

[comment]: # ({/4e991867-4dc66e0f})

[comment]: # ({6712317d-9e83d9fa})
#### Columns

Columns have common parameters and additional parameters depending on the configuration of the *Item* parameter.

::: noteclassic
For all parameters related to columns, the number in the property name (e.g. columns.0.name) references a column for which the parameter is configured.
:::

[comment]: # ({/6712317d-9e83d9fa})

[comment]: # ({09315a94-9d1d7a63})
The following parameters are supported for all columns.

|Parameter|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-----|-|-----|-------------------|
|*Name*|1|columns.0.name|Any string value.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *required*|
|*Item*|4|columns.0.itemid|[Item](/manual/api/reference/item/get) ID.<br><br>When configuring the widget on a [template dashboard](/manual/api/reference/templatedashboard/object), only items configured on the template should be set.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *required*|
|*Base color*|1|columns.0.base_color|Hexadecimal color code (e.g. `FF0000`).<br><br>Default: `""` (empty).|

[comment]: # ({/09315a94-9d1d7a63})

[comment]: # ({ee33d689-af9419a3})
The following column parameters are supported if the configured *Item* is a numeric type item.

|Parameter|<|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-|--------|--|--------|-------------------------------|
|*Display*|<|0|columns.0.display|1 - *(default)* As is;<br>2 - Bar;<br>3 - Indicators.|
|*Min*|<|1|columns.0.min|Any numeric value.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *supported* if *Display* is set to "Bar" or "Indicators"|
|*Max*|<|1|columns.0.max|Any numeric value.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *supported* if *Display* is set to "Bar" or "Indicators"|
|*Thresholds*|<|<|<|<|
|<|*Color*|1|columns.0.thresholds.0.color|Hexadecimal color code (e.g. `FF0000`).|
|^|*Threshold*|1|columns.0.thresholds.0.threshold|Any numeric value. [Suffixes](/manual/appendix/suffixes) (e.g. "1d", "2w", "4K", "8G") are supported.|
|*History data*|<|0|columns.0.history|0 - *(default)* Auto;<br>1 - History;<br>2 - Trends.|

[comment]: # ({/ee33d689-af9419a3})

[comment]: # ({611b22e9-a76717c9})
The following column parameters are supported if the configured *Item* is a character, text, or log type item.

|Parameter|<|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-|--------|--|--------|-------------------------------|
|*Highlights*|<|<|<|<|
|<|*Highlight*|1|columns.0.highlights.0.color|Hexadecimal color code (e.g. `FF0000`).|
|^|*Threshold*|1|columns.0.highlights.0.pattern|Any regular expression.|
|*Display*|<|0|columns.0.display|1 - *(default)* As is;<br>4 - HTML;<br>5 - Single line.|
|<|*Single line*|0|columns.0.max_length|Possible values range from 1-500.<br><br>Default: 100.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *supported* if *Display* is set to "Single line"|
|*Use monospace font*|<|0|columns.0.monospace_font|0 - *(default)* Use default font;<br>1 - Use monospace font.|
|*Display local time*|<|0|columns.0.local_time|0 - *(default)* Display timestamp;<br>1 - Display local time.<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *supported* if *Item* is set to log type item, and *Show timestamp* is set to "Enabled"|

[comment]: # ({/611b22e9-a76717c9})

[comment]: # ({1708ffad-a0f10af9})
The following column parameters are supported if the configured *Item* is a binary type item.

|Parameter|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-----|-|-----|-------------------|
|*Show thumbnail*|1|columns.0.show_thumbnail|0 - *(default)* Disabled;<br>1 - Enabled.|

[comment]: # ({/1708ffad-a0f10af9})

[comment]: # ({61d768a0-e71bd19e})
#### Advanced configuration

The following advanced configuration parameters are supported for the *Item history* widget.

|Parameter|<|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-|--------|--|--------|-------------------------------|
|*New values*|<|0|sortorder|0 - *(default)* Top;<br>1 - Bottom.|
|*Show timestamp*|<|0|show_timestamp|0 - *(default)* Disabled;<br>1 - Enabled.|
|*Show column header*|<|0|show_column_header|0 - Off;<br>1 - Horizontal;<br>2 - *(default)* Vertical.|
|*Time period*|<|1|time_period.\_reference|`DASHBOARD._timeperiod` - set the [*Time period* selector](/manual/web_interface/time_period_selector) as the data source;<br>`ABCDE._timeperiod` - set a [compatible widget](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (with its *Reference* parameter set to "`ABCDE`") as the data source.<br><br>Default: `DASHBOARD._timeperiod`<br><br>Alternatively, you can set the time period only in the *From* and *To* parameters.|
|<|*From*|1|time_period.from|Valid time string in absolute (`YYYY-MM-DD hh:mm:ss`) or [relative](/manual/web_interface/time_period_selector) time syntax (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *supported* if *Time period* is not set<br>- *required* if `time_period.to` is set|
|^|*To*|1|time_period.to|Valid time string in absolute (`YYYY-MM-DD hh:mm:ss`) or [relative](/manual/web_interface/time_period_selector) time syntax (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Parameter behavior](/manual/api/reference_commentary#parameter-behavior):<br>- *supported* if *Time period* is not set<br>- *required* if `time_period.from` is set|

[comment]: # ({/61d768a0-e71bd19e})

[comment]: # ({58b1f238-3c8c1e01})
### Examples

The following examples aim to only describe the configuration of the dashboard widget field objects for the *Item history* widget.
For more information on configuring a dashboard, see [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/58b1f238-3c8c1e01})

[comment]: # ({01c41856-c7d6dbca})
#### Configuring an *Item history* widget

Configure an *Item history* widget that displays latest data for two numeric items "42269" and "42270".
In addition, configure the item columns to be displayed vertically, with column names displayed horizontally; limit the display to 15 lines of data and include a separate timestamp column.

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dashboard.create",
    "params": {
        "name": "My dashboard",
        "display_period": 30,
        "auto_start": 1,
        "pages": [
            {
                "widgets": [
                    {
                        "type": "itemhistory",
                        "name": "Item history",
                        "x": "0",
                        "y": "0",
                        "width": "18",
                        "height": "6",
                        "view_mode": "0",
                        "fields": [
                            {
                                "type": "0",
                                "name": "layout",
                                "value": "1"
                            },
                            {
                                "type": "1",
                                "name": "columns.0.name",
                                "value": "CPU utilization"
                            },
                            {
                                "type": "4",
                                "name": "columns.0.itemid",
                                "value": "42269"
                            },
                            {
                                "type": "1",
                                "name": "columns.1.name",
                                "value": "Memory utilization"
                            },
                            {
                                "type": "4",
                                "name": "columns.1.itemid",
                                "value": "42270"
                            },
                            {
                                "type": "0",
                                "name": "show_lines",
                                "value": "15"
                            },
                            {
                                "type": "0",
                                "name": "show_timestamp",
                                "value": "1"
                            },
                            {
                                "type": "0",
                                "name": "show_column_header",
                                "value": "1"
                            },
                            {
                                "type": "1",
                                "name": "reference",
                                "value": "KIVKD"
                            }
                        ]
                    }
                ]
            }
        ],
        "userGroups": [
            {
                "usrgrpid": 7,
                "permission": 2
            }
        ],
        "users": [
            {
                "userid": 1,
                "permission": 3
            }
        ]
    },
    "id": 1
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "dashboardids": [
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/01c41856-c7d6dbca})

[comment]: # ({e9d30322-d8c32fe2})
### See also

-   [Dashboard widget field](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-d8c32fe2})
