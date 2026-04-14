[comment]: # ({8834ae11-8834ae11})
# 1 Simple graphs

[comment]: # ({/8834ae11-8834ae11})

[comment]: # ({9eb7e8df-ee01df62})
#### Overview

Simple graphs are provided for the visualization of data gathered by items.

No configuration effort is required on the user part to view simple graphs.
They are freely made available by Zabbix.

Just go to *Monitoring > Latest data* and click on the Graph link for the respective item and a graph will be displayed.

![](../../../../../assets/en/manual/config/simple_graph.png){width="600"}

::: noteclassic
Simple graphs are provided for all numeric items.
For textual items, a link to History is available in *Monitoring > Latest data*.
:::

[comment]: # ({/9eb7e8df-ee01df62})

[comment]: # ({424ddf54-efbcf065})
#### Time period selector

The *Time period* selector above the graph allows to select often required periods with one mouse click.
For more information, see [*Time period selector*](/manual/web_interface/time_period_selector).

[comment]: # ({/424ddf54-efbcf065})

[comment]: # ({4ba908b7-ed81d3b9})
#### Recent data vs longer periods

For very recent data a **single** line is drawn connecting each received value.
The single line is drawn as long as there is at least one horizontal pixel available for one value.

For data that show a longer period **three lines** are drawn - a dark green one shows the average, while a light pink and a light green line shows the maximum and minimum values at that point in time.
The space between the highs and the lows is filled with yellow background.

Working time (working days) is displayed in graphs as a white background, while non-working time is displayed in gray (with the *Original blue* default frontend theme).

![](../../../../../assets/en/manual/config/graph_working_time.png){width="550"}

Working time is always displayed in simple graphs, whereas displaying it in [custom graphs](custom#configuring_custom_graphs) is a user preference.

Working time is not displayed if the graph shows more than 3 months.

[comment]: # ({/4ba908b7-ed81d3b9})

[comment]: # ({7c223212-68e23d3c})
##### Trigger lines

[Simple triggers](/manual/web_interface/frontend_sections/dashboards/widgets/graph#displaying-options) are displayed as lines with black dashes over trigger severity color - take note of the blue line on the graph and the trigger information displayed in the legend.
Up to 3 trigger lines can be displayed on the graph; if there are more triggers then the triggers with lower severity are prioritized.
Triggers are always displayed in simple graphs, whereas displaying them in [custom graphs](custom#configuring_custom_graphs) is a user preference.

![simple\_graph\_trigger.png](../../../../../assets/en/manual/config/simple_graph_trigger.png)

[comment]: # ({/7c223212-68e23d3c})

[comment]: # ({09ca7a72-73844604})
##### Generating from history/trends

Graphs can be drawn based on either item [history or trends](/manual/config/items/history_and_trends).

For the users who have frontend [debug mode](/manual/web_interface/debug_mode) activated, a gray, vertical caption is displayed at the bottom right of a graph indicating where the
data come from.

Several factors influence whether history of trends is used:

-   longevity of item history.
    For example, item history can be kept for 14 days.
    In that case, any data older than the fourteen days will be coming from trends.
-   data congestion in the graph.
    If the amount of seconds to display in a horizontal graph pixel exceeds 3600/16, trend data are displayed (even if item history is still available for the same period).
-   if trends are disabled, item history is used for graph building - if
    available for that period.

[comment]: # ({/09ca7a72-73844604})

[comment]: # ({351b157b-6c7528e4})
#### Absence of data

For items with a regular update interval, nothing is displayed in the graph if item data are not collected.

However, for trapper items and items with a scheduled update interval (and regular update interval set to 0), a straight line is drawn leading up to the first collected value and from the last collected value to the end of graph; the line is on the level of the first/last value respectively.

[comment]: # ({/351b157b-6c7528e4})

[comment]: # ({b147ad35-2cc477ad})
#### Switching to raw values

A dropdown on the upper right allows to switch from the simple graph to the *Values/500 latest values* listings.
This can be useful for viewing the numeric values making up the graph.

The values represented here are raw, i.e. no units or postprocessing of values is used.
Value mapping, however, is applied.

[comment]: # ({/b147ad35-2cc477ad})

[comment]: # ({8625ab6d-8625ab6d})
#### Known issues

See [known issues](/manual/installation/known_issues#graphs) for graphs.

[comment]: # ({/8625ab6d-8625ab6d})
