[comment]: # ({0808b0e0-0808b0e0})
# 1 Graphs

[comment]: # ({/0808b0e0-0808b0e0})

[comment]: # ({4bfb3c99-f1736522})
#### Overview

Host graphs can be accessed from *Monitoring → Hosts* by clicking on
Graphs for the respective host.

Any [custom graph](/manual/config/visualization/graphs/custom) that has
been configured for the host can be displayed, as well as any [simple graph](/manual/config/visualization/graphs/simple).

![](../../../../../../assets/en/manual/web_interface/graphs.png){width="600"}

Graphs are sorted by:

-   graph name (custom graphs)
-   item name (simple graphs)

Graphs for disabled hosts are also accessible.

[comment]: # ({/4bfb3c99-f1736522})

[comment]: # ({336bb132-1c009200})
##### Time period selector

Take note of the time period selector above the graph.
It allows selecting often required periods with one mouse click.

See also: [*Time period selector*](/manual/web_interface/time_period_selector)

[comment]: # ({/336bb132-1c009200})

[comment]: # ({74270ff3-1d7a6bb0})
##### Using filter

To view a specific graph, select it in the filter. The filter allows to
specify the host, the graph name and the *Show* option (all/host graphs/simple graphs).

![](../../../../../../assets/en/manual/web_interface/graph_filter.png){width="600"}

If no host is selected in the filter, no graphs are displayed.

[comment]: # ({/74270ff3-1d7a6bb0})

[comment]: # ({79d46e7f-29352749})
##### Using subfilter

The subfilter allows to further modify the filtering from the main filter.

It contains clickable links for a quick access to related graphs. Graphs are related by common entity - tag name or value. When a tag name/value is clicked, it is highlighted with a gray background, and graphs are immediately filtered (no need to click *Apply* in the main filter).
Clicking another tag name/value adds it to the filtered results.
Clicking the tag name/value again removes the filtering.

Subfilters are generated based on the filtered data, which is limited to 1000 records. If you want to see more records in the subfilter, you need to increase the value of *Limit for search and filter results* parameter (in *Administration* -> *General* -> *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*). 

Unlike the main filter, the subfilter is updated together with each table refresh request 
to always get up-to-date information of available filtering options and their counter 
numbers.

The number of entities displayed is limited to 100 horizontally. If there are more, 
a three-dot icon is displayed at the end; it is not clickable. Vertical lists 
(such as tags with their values) are limited to 20 entries. If there are more, 
a three-dot icon is displayed; it is not clickable.

A number next to each clickable entity indicates the number of graphs it has in the 
results of the main filter.

Once one entity is selected, the numbers with other available entities are displayed 
with a plus sign indicating how many graphs may be added to the current selection.

[comment]: # ({/79d46e7f-29352749})

[comment]: # ({84099469-1e6dcc6e})
##### Buttons

View mode buttons, being common for all sections, are described on the
[Monitoring](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons)
page.

[comment]: # ({/84099469-1e6dcc6e})
