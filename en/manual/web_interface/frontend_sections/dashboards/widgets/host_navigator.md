[comment]: # ({38a58fd8-a33f6eaa})
# 14 Host navigator

[comment]: # ({/38a58fd8-a33f6eaa})

[comment]: # ({c6eab87f-b8a851ac})
#### Overview

The host navigator widget displays hosts based on various filtering and grouping options.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_navigator.png)

The widget also allows to control the information displayed in other widgets based on the selected host.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_navigator_control.png){width="600"}

Groups by which hosts are organized can be expanded or collapsed.

For groups, problems, and hosts in maintenance, additional details are accessible by mouseover hints.

[comment]: # ({/c6eab87f-b8a851ac})

[comment]: # ({c5b647eb-bdc1631f})
#### Configuration

To configure, select *Host navigator* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_navigator_configuration.png){width="600"}

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Host groups*|Select host groups.<br>Alternatively, select a compatible widget as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) for host groups.<br>This field is auto-complete, so starting to type the name of a group will offer a dropdown of matching groups.<br>Selecting a parent host group implicitly selects all nested host groups; if no host groups are selected, the widget will display all hosts from all host groups.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Host patterns*|Enter host patterns or select existing hosts as host patterns. Hosts that match the specified patterns will be displayed on the host navigator.<br>This field is auto-complete, so starting to type the name of a host will offer a dropdown of matching hosts.<br>If no hosts are selected, the widget will display all hosts.<br><br>Wildcard patterns may be used for selection (for example, `*` will return hosts that match zero or more characters; `Zabbix*` will return hosts that start with "Zabbix").<br>To specify a wildcard pattern, enter the string manually and press *Enter*. When you start typing, a dropdown list will show matching hosts limited to those belonging to hosts within selected *Host groups*, if any.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Host status*|Filter which hosts to display based on their status (any, enabled, disabled).<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Host tags*|Specify tags to filter the hosts displayed in the widget.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set.<br>Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Severity*|Mark problem severities to filter hosts with problems to be displayed in the widget.<br>If no severities are marked, all hosts with all problems will be displayed.|
|*Show hosts in maintenance*|Mark this checkbox to display hosts in maintenance (in this case, maintenance icon will be shown next to the host name).<br><br>This parameter is labeled *Show data in maintenance* when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|
|*Show problems*|Filter which problems to display with the hosts in the widget based on their status (all, unsuppressed, none).|
|*Group by*|Add a grouping attribute by which to group the selected hosts:<br>**Host group** - group hosts by their host group;<br>**Tag value** - enter a tag name to group hosts by the values of this tag (for example, enter "city" to group hosts by values "Riga", "Tokyo", etc.);<br>**Severity** - group hosts by their problem severities.<br><br>If *Show problems* is configured to display problems, they are displayed as follows:<br>- for each severity group, only the corresponding problem count is displayed;<br>- for each host, all its problem counts are displayed.<br>Note that hosts will be grouped only by those severities marked in the *Severity* parameter; if no severities are marked, all hosts will be grouped by all severities.<br><br>Grouping attributes can be reordered by dragging up or down by the handle before the group name. Note that grouping attribute order determines group nesting order. For example, specifying multiple tag names (1: color, 2: city) will result in hosts being grouped by color (red, blue, etc.) and then by city (Riga, Tokyo, etc.).<br><br>A host may be displayed in multiple groups depending on the configured grouping attributes (for example, when grouping by host group and the host belongs to multiple host groups). Clicking such hosts selects and highlights them in all groups.<br>Hosts that do not match the configured grouping attributes are displayed in the *Uncategorized* group.<br><br>Up to 10 grouping attributes can be specified, and all must be unique.<br>If no grouping attributes are specified, hosts will not be grouped.|
|*Host limit*|Enter the maximum number of hosts to be displayed. Possible values range from 1-9999.<br><br>When more hosts are available for displaying than the set limit, a corresponding message is shown below the displayed hosts (for example, "100 of 100+ hosts are shown").<br>Note that the configured host limit also affects the display of configured groups; for example, if host limit is set to 100 and hosts are grouped by tag values (more than 200), only the first 100 tag values with the corresponding hosts will be displayed in the widget.<br><br>This parameter is not affected by the *Limit for search and filter results* parameter in *Administration* → *General* → [*GUI*](/manual/web_interface/frontend_sections/administration/general#gui).<br><br>This parameter is not available when configuring the widget on a [template dashboard](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/c5b647eb-bdc1631f})
