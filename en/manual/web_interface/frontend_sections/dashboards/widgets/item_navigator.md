[comment]: # ({227b00b1-556ce256})
# 16 Item navigator

[comment]: # ({/227b00b1-556ce256})

[comment]: # ({35ae0246-c52f9ede})
#### Overview

The item navigator widget displays items based on various filtering and grouping options.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/item_navigator.png)

The widget also allows to control the information displayed in other widgets based on the selected item.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/item_navigator_control.png){width="600"}

Groups by which items are organized can be expanded or collapsed.

For groups and problems, additional details are accessible by mouseover hints.

[comment]: # ({/35ae0246-c52f9ede})

[comment]: # ({156aba5d-c2f92fd4})
#### Configuration

To configure, select *Item navigator* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/item_navigator_configuration.png){width="600"}

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Host groups*|Select host groups.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for host groups.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>Selecting a parent host group implicitly selects all nested host groups; if no host groups are selected, the widget will display items belonging to all hosts from all host groups.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Select hosts.<br>Alternatively, select a compatible widget or the dashboard as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for hosts.<br>This field is auto-complete, so starting to type the name of a host will offer a dropdown of matching hosts.<br>If no hosts are selected, the widget will display items belonging to all hosts.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Host tags*|Specify tags to filter the items displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set.<br>Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Item patterns*|Enter item patterns or select existing items as item patterns. Items that match the specified patterns will be displayed on the item navigator.<br><br>Wildcard patterns may be used for selection (for example, `*` will return items that match zero or more characters; `Zabbix*` will return items that start with "Zabbix").<br>To specify a wildcard pattern, enter the string manually and press *Enter*. When you start typing, a dropdown list will show matching items limited to those belonging to selected *Hosts* or hosts within selected *Host groups*, if any. The wildcard symbol is always interpreted, therefore, it is not possible to add, for example, an item named *item\** individually, if there are other matching items (e.g., item2, item3).<br><br>When configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards), this parameter allows selecting only [items configured on the template](/manual/config/templates/template#adding-items-triggers-graphs).|
|*Item tags*|Specify tags to filter the items displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set.<br>Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.|
|*State*|Filter which items to display based on their state (all, normal, not supported).|
|*Show problems*|Filter which problems to display with items based on their status (all, unsuppressed, none).|
|*Group by*|Add a grouping attribute by which to group items:<br>**Host group** - group items by host groups of their hosts;<br>**Host name** - group items by their hosts;<br>**Host tag value** - enter a tag name to group items by the values of this host tag (for example, enter "city" to group items by values "Riga", "Tokyo", etc.);<br>**Item tag value** - enter a tag name to group items by the values of this item tag (for example, enter "component" to group items by values "cpu", "memory", etc.).<br><br>Grouping attributes can be reordered by dragging up or down by the handle before the group name. Note that grouping attribute order determines group nesting order. For example, specifying multiple host tag names (1: color, 2: city) will result in items being grouped by color (red, blue, etc.) and then by city (Riga, Tokyo, etc.).<br><br>An item may be displayed in multiple groups depending on the configured grouping attributes (for example, when grouping by host group and the item's host belongs to multiple host groups). Clicking such items selects and highlights them in all groups.<br>Items that do not match the configured grouping attributes are displayed in the *Uncategorized* group.<br><br>If *Show problems* is configured to display problems, they are displayed as follows:<br>- for each group, all subordinate item problem count is displayed;<br>- for each item, only its problem count is displayed.<br><br>Up to 10 grouping attributes can be specified, and all must be unique.<br>If no grouping attributes are specified, items will not be grouped.|
|*Item limit*|Enter the maximum number of items to be displayed. Possible values range from 1-9999.<br><br>When more items are available for displaying than the set limit, a corresponding message is shown below the displayed items (for example, "100 of 100+ items are shown").<br>Note that the configured item limit also affects the display of configured groups; for example, if item limit is set to 100 and items are grouped by their hosts (each containing 200 items), only the first host with its 100 items will be displayed in the widget.<br><br>This parameter is not affected by the *Limit for search and filter results* parameter in *Administration* → *General* → [*GUI*](/manual/web_interface/frontend_sections/administration/general#gui).|

[comment]: # ({/156aba5d-c2f92fd4})
