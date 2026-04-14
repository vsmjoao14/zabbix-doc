[comment]: # ({0a5b80a4-04251815})
# 1 Dashboard widgets

[comment]: # ({/0a5b80a4-04251815})

[comment]: # ({5d4749bc-6b9b82d5})
#### Overview

This section provides the details of parameters that are common for [dashboard](/manual/web_interface/frontend_sections/dashboards) widgets.

#### Common parameters

The following parameters are common for every single widget:

|   |   |
|--|--------|
|*Name*|Enter a widget name.|
|*Refresh interval*|Configure the default refresh interval.<br><br>Default refresh intervals for widgets range from *No refresh* to *15 minutes* depending on the type of the widget. For example:<br>- *No refresh* for *URL* widget;<br>- *1 minute* for *Action log* widget;<br>- *15 minutes* for *Clock* widget.<br><br>Refresh intervals can be set to a default value for all users. Switch the dashboard to [editing mode](/manual/web_interface/frontend_sections/dashboards#viewing-a-dashboard), click the [edit a widget](/manual/web_interface/frontend_sections/dashboards#editing-widgets) button and select the desired refresh interval from the dropdown list.<br><br>Each user can also set their own widget refresh interval. In dashboard [viewing mode](/manual/web_interface/frontend_sections/dashboards#viewing-a-dashboard), click the three dots ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/edit_button_widget_view.png) button on a widget and select the desired refresh interval from the dropdown list. Note that a user's unique refresh interval takes priority over the widget setting and is preserved even when the widget's setting is modified.|
|*Show header*|Mark the checkbox to permanently display the widget header.<br>When unmarked, the header is hidden to save space and becomes visible only on widget mouseover (both in view and edit modes). The header is also semi-visible when dragging a widget to a new place.|

#### Specific parameters

To see specific parameters for each widget, go to individual widget pages:

-   [Action log](/manual/web_interface/frontend_sections/dashboards/widgets/action_log)
-   [Clock](/manual/web_interface/frontend_sections/dashboards/widgets/clock)
-   [Data overview](/manual/web_interface/frontend_sections/dashboards/widgets/data_overview) (deprecated; will be removed in the upcoming major release)
-   [Discovery status](/manual/web_interface/frontend_sections/dashboards/widgets/discovery_status)
-   [Favorite graphs](/manual/web_interface/frontend_sections/dashboards/widgets/favorite_graphs)
-   [Favorite maps](/manual/web_interface/frontend_sections/dashboards/widgets/favorite_maps)
-   [Gauge](/manual/web_interface/frontend_sections/dashboards/widgets/gauge)
-   [Geomap](/manual/web_interface/frontend_sections/dashboards/widgets/geomap)
-   [Graph](/manual/web_interface/frontend_sections/dashboards/widgets/graph)
-   [Graph (classic)](/manual/web_interface/frontend_sections/dashboards/widgets/graph_classic)
-   [Graph prototype](/manual/web_interface/frontend_sections/dashboards/widgets/graph_prototype)
-   [Honeycomb](/manual/web_interface/frontend_sections/dashboards/widgets/honeycomb)
-   [Host availability](/manual/web_interface/frontend_sections/dashboards/widgets/host_availability)
-   [Host navigator](/manual/web_interface/frontend_sections/dashboards/widgets/host_navigator)
-   [Item history](/manual/web_interface/frontend_sections/dashboards/widgets/item_history)
-   [Item navigator](/manual/web_interface/frontend_sections/dashboards/widgets/item_navigator)
-   [Item value](/manual/web_interface/frontend_sections/dashboards/widgets/item_value)
-   [Map](/manual/web_interface/frontend_sections/dashboards/widgets/map)
-   [Map navigation tree](/manual/web_interface/frontend_sections/dashboards/widgets/map_tree)
-   [Pie chart](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart)
-   [Problem hosts](/manual/web_interface/frontend_sections/dashboards/widgets/problem_hosts)
-   [Problems](/manual/web_interface/frontend_sections/dashboards/widgets/problems)
-   [Problems by severity](/manual/web_interface/frontend_sections/dashboards/widgets/problems_severity)
-   [SLA report](/manual/web_interface/frontend_sections/dashboards/widgets/sla_report)
-   [System information](/manual/web_interface/frontend_sections/dashboards/widgets/system)
-   [Top hosts](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts)
-   [Top triggers](/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers)
-   [Trigger overview](/manual/web_interface/frontend_sections/dashboards/widgets/trigger_overview)
-   [URL](/manual/web_interface/frontend_sections/dashboards/widgets/url)
-   [Web monitoring](/manual/web_interface/frontend_sections/dashboards/widgets/web_monitoring)

[comment]: # ({/5d4749bc-6b9b82d5})

[comment]: # ({94fea10c-73464aae})
#### Dynamic parameters

Multiple widgets have parameters that enable them to share configuration data between other widgets or the dashboard.

[comment]: # ({/94fea10c-73464aae})

[comment]: # ({97b3a773-f5a45091})
##### Host groups, Hosts, Item, Item list

The *Host groups*, *Hosts*, *Item*, and *Item list* (since Zabbix 7.0.1) parameters allow selecting either the respective entities or a data source containing either host groups, hosts or items for which the widget can display data.

For *Host groups*, *Item*, and *Item list* parameters, the data source can be a compatible widget from the same dashboard.

For *Hosts* parameter, the data source can be a compatible widget from the same dashboard or the dashboard itself.

::: noteclassic
The *Map* widget can also broadcast host group and host data to compatible widgets.
For more information, see [Widget behavior](#widget-behavior).
:::

[comment]: # ({/97b3a773-f5a45091})

[comment]: # ({29f4f0bb-321a9686})
##### Override host

The *Override host* parameter allows selecting a data source containing a host for which the widget can display data.
The data source can be a compatible widget from the same dashboard or the dashboard itself.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/override_host.png){width="600"}

-   To specify a [compatible widget](#widget-compatibility), enter its name and select it.
    Alternatively, click the *Select* button (or the dropdown button, then "Widget") to open a pop-up of available widgets.

-   To specify a dashboard, click the dropdown button, then "Dashboard".
    After [saving](/manual/web_interface/frontend_sections/dashboards#editing-a-dashboard) the dashboard, the *Host* selector will appear at the top of the dashboard.

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/dynamic_selection.png){width="600"}

[comment]: # ({/29f4f0bb-321a9686})

[comment]: # ({76893c3d-e27baf62})
##### Time period

The *Time period* parameter allows selecting a data source containing a time period for which the widget can display data.
The data source can be a compatible widget from the same dashboard, the dashboard itself, or the time period configured on the widget itself.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/time_period.png)

-   To specify a [compatible widget](#widget-compatibility), set *Time period* to "Widget", enter its name and select it.
    Alternatively, click the *Select* button to open a pop-up of available widgets.

-   To specify a dashboard, set *Time period* to "Dashboard".
    After [saving](/manual/web_interface/frontend_sections/dashboards#editing-a-dashboard) the dashboard, the [*Time period* selector](/manual/web_interface/time_period_selector) will appear at the top of the dashboard.

-   To configure the time period on the widget itself, set *Time period* to "Custom" and enter or select the start and end of the time period.

::: noteclassic
Regardless of the widget's *Time period* configuration, compatible widgets can use it as a data source for the time period.
:::

[comment]: # ({/76893c3d-e27baf62})

[comment]: # ({caa09336-3ecd53f4})
##### Widget behavior

Widgets differ in how they **broadcast** data to other widgets.

All widgets capable of broadcasting data begin doing so automatically upon creation.
For example, the *Graph* widget immediately broadcasts time period data to listening widgets.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_constant.png){width="600"}

Widgets supporting entity selection (e.g., *Item navigator*) automatically broadcast data for the first available entity.
For example, the *Item navigator* widget broadcasts data for the first item in its item list.
When a different item is selected, it broadcasts data for that item.
On mouseover, the item is highlighted in light blue color; on selection, it is highlighted in yellow color.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_selected_item.png){width="600"}

The *Map* widget also automatically broadcasts data for the first available element (e.g., host), which is closest to the top-left corner of the widget's viewport (for *Geomap* widget, closest to the center of the widget's viewport).
When a different element is selected, it broadcasts data for that element.
On mouseover, the element is highlighted in light blue color; on selection, it is highlighted in dark blue color.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_selected_map.png){width="600"}

::: noteclassic
Before Zabbix 7.0.7, some widgets broadcast data automatically, while others require an entity to be selected first.
For example, the *Item navigator* widget broadcasts item data only when a specific item is selected.
:::

Widgets also have specific behaviors when **listening** for data from other widgets:

-   If the data source widget is not broadcasting data, the listening widget enters the *Awaiting data* state.
-   If the data source widget has been deleted, replaced with an incompatible widget, or moved to another dashboard page, the listening widget enters the *Referred widget is unavailable* state.
-   If the specified host in the data source (widget or dashboard) lacks the entity configured in the listening widget (item, graph, map, etc.) or if the user lacks permissions to access the host, the listening widget displays the following message: *"No permissions to referred object or it does not exist!"*

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_nodata.png)

For the broadcasting and listening capabilities of each widget, see [Widget compatibility](#widget-compatibility).

[comment]: # ({/caa09336-3ecd53f4})

[comment]: # ({115e1098-6c9c6f9e})
##### Widget compatibility

Some widgets can broadcast configuration data to other widgets, some can listen for data, and some can do both. For example:

-   The *Action log* widget can only retrieve time period data from *Graph*, *Graph (classic)*, and *Graph prototype* widgets.
-   The *Geomap* widget can broadcast host data to widgets that listen for it (*Data overview*, *Honeycomb*, etc.) and can also listen for host group and host data from widgets that broadcast it (*Honeycomb*, *Problem hosts*, etc.).
-   The *Clock* widget cannot broadcast or listen for any data.

The following table outlines the broadcasting and listening capabilities of each widget.

|Widget|Broadcasts|Listens|
|--|----|----|
|*Action log*|-|Time period|
|*Clock*|-|-|
|*Data overview*|-|Host groups, Hosts|
|*Discovery status*|-|-|
|*Favorite graphs*|-|-|
|*Favorite maps*|-|-|
|*Gauge*|-|Hosts, Items|
|*Geomap*|Hosts|Host groups, Hosts|
|*Graph*|Time period|Items, Time period|
|*Graph (classic)*|Time period|Hosts, Items, Graphs, Time period|
|*Graph prototype*|Time period|Hosts, Time period|
|*Honeycomb*|Hosts, Items|Host groups, Hosts|
|*Host availability*|-|Host groups|
|*Host navigator*|Hosts|Host groups|
|*Item history*|Items|Hosts, Time period|
|*Item navigator*|Items|Host groups, Hosts|
|*Item value*|-|Hosts, Items, Time period|
|*Map*|Host groups, Hosts|Maps|
|*Map navigation tree*|Maps|-|
|*Pie chart*|-|Items, Time period|
|*Problem hosts*|Host groups|Host groups, Hosts|
|*Problems*|Events|Host groups, Hosts|
|*Problems by severity*|Host groups|Host groups, Hosts|
|*SLA report*|-|-|
|*System information*|-|-|
|*Top hosts*|Hosts|Host groups, Hosts|
|*Top triggers*|-|Time period|
|*Trigger overview*|-|Host groups, Hosts|
|*URL*|-|Hosts|
|*Web monitoring*|Host groups|Host groups, Hosts|

[comment]: # ({/115e1098-6c9c6f9e})
