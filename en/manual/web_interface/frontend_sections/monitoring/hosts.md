[comment]: # ({cad9ee1a-ae6d2ebd})
# 2 Hosts

[comment]: # ({/cad9ee1a-ae6d2ebd})

[comment]: # ({eb9b3377-26f6fa20})
#### Overview

The *Monitoring → Hosts* section displays a full list of monitored hosts
with detailed information about host interface, availability, tags,
current problems, status (enabled/disabled), and links to easily
navigate to the host's latest data, problem history, graphs, dashboards
and web scenarios.

![](../../../../../assets/en/manual/web_interface/monitoring_hosts.png){width="600"}

|Column|Description|
|--|--------|
|*Name*|The visible host name. Clicking on the name brings up the [host menu](/manual/web_interface/menu/host_menu).<br>An orange wrench icon ![](../../../../../assets/en/manual/web_interface/frontend_sections/configuration/maintenance_wrench_icon.png) after the name indicates that this host is in maintenance.<br>Click on the column header to sort hosts by name in ascending or descending order.|
|*Interface*|The main interface of the host is displayed.|
|*Availability*|Host availability per configured interface is displayed.<br><br>Availability icons represent host interface current status on Zabbix server. Therefore, if you disable a host in the frontend, its availability will update after Zabbix server has synchronized the configuration changes. Similarly, if you enable a host, its availability will update after Zabbix server has synchronized the configuration changes and polled the host.<br><br>Availability icons represent only those interface types (Agent, SNMP, IPMI, JMX) that are configured.<br>Hovering over the icon displays a pop-up with a list of all interfaces of the same type with details, status, and errors. For Agent interface, the pop-up displays interfaces (passive) and active checks. If a host has active checks only, the Agent interface icon is displayed even if the host does not have an Agent interface configured.<br>The column is empty for hosts with no interfaces.<br><br>The status of a single host interface is determined by the connection between an enabled item using the interface and the host. The status can be:<br>**Available** - the connection to the host was successful;<br>**Not available** - the connection to the host was unsuccessful (timeout, firewall issues, etc.);<br>**Unknown** - the connection to the host has not been attempted or the result is unknown.<br>For additional details on how Zabbix server determines interface status, see [Unknown interface status](/manual/web_interface/frontend_sections/data_collection/hosts#unknown-interface-status) and [Unreachable/unavailable host interface settings](/manual/appendix/items/unreachability).<br><br>The status of all host interfaces of a single type (Agent, SNMP, IPMI, JMX) is determined by those interfaces that are used by at least one enabled item. The status is indicated by the icon color:<br>**Green** - all interfaces are available;<br>**Yellow** - at least one interface is not available, and at least one is available or unknown;<br>**Red** - all interfaces are not available;<br>**Gray** - at least one interface is unknown, but none are not available.<br>Before Zabbix 7.0.10, this status is determined by all interfaces of the same type, regardless of whether any items use them.<br><br>**Active check availability.** If at least one active check is enabled on the host, active checks also affect the total Agent interface availability as described above. To determine active check availability, heartbeat messages are sent in the agent active check thread. The frequency of heartbeat messages is controlled by the `HeartbeatFrequency` parameter in Zabbix [agent](/manual/appendix/config/zabbix_agentd) or [agent 2](/manual/appendix/config/zabbix_agent2) configuration (default 60 seconds, range 0-3600). Active checks are considered not available when the active check heartbeat is older than 2 x HeartbeatFrequency seconds.<br>**Note:** Zabbix agents older than version 6.2.x do not send active check heartbeats, so the availability of their hosts remains unknown.|
|*Tags*|[Tags](/manual/config/tagging) of the host and all linked templates, with macros unresolved.|
|*Status*|Host status - *Enabled* or *Disabled*.<br>Click on the column header to sort hosts by status in ascending or descending order.|
|*Latest data*|Clicking on the link will open the *Monitoring - Latest data* page with all the latest data collected from the host.<br> The number of items with latest data is displayed in gray.|
|*Problems*| The number of open host problems sorted by severity. The color of the square indicates problem severity. The number on the square means the number of problems for the given severity.<br>Clicking on the icon will open *Monitoring - Problems* page for the current host. <br>If a host has no problems, a link to the *Problems* section for this host is displayed as text. <br>Use the filter to select whether suppressed problems should be included (not included by default).|
|*Graphs*|Clicking on the link will display graphs configured for the host. The number of graphs is displayed in gray.<br>If a host has no graphs, the link is disabled (gray text) and no number is displayed.|
|*Dashboards*|Clicking on the link will display dashboards configured for the host. The number of dashboards is displayed in gray.<br>If a host has no dashboards, the link is disabled (gray text) and no number is displayed.|
|*Web*|Clicking on the link will display web scenarios configured for the host. The number of web scenarios is displayed in gray.<br>If a host has no web scenarios, the link is disabled (gray text) and no number is displayed.|

[comment]: # ({/eb9b3377-26f6fa20})

[comment]: # ({bd285dea-bd285dea})
##### Buttons

*Create host* allows to create a [new host](/manual/config/hosts/host).
This button is available for Admin and Super Admin users only.

View mode buttons being common for all sections are described on the
[Monitoring](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons)
page.

[comment]: # ({/bd285dea-bd285dea})

[comment]: # ({407ea1e6-159cadac})
#### Using filter

You can use the filter to display only the hosts you are interested in.
For better search performance, data is searched with macros unresolved.

The filter is located above the table. It is possible to filter hosts by
name, host group, IP or DNS, interface port, tags, problem severity,
status (enabled/disabled/any); you can also select whether to display
suppressed problems and hosts that are currently in maintenance.

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/monitoring_hosts_filter.png){width="600"}

|Parameter|Description|
|--|--------|
|*Name*|Filter by visible host name.|
|*Host groups*|Filter by one or more host groups.<br>Specifying a parent host group implicitly selects all nested host groups.|
|*IP*|Filter by IP address.|
|*DNS*|Filter by DNS name.|
|*Port*|Filter by port number.|
|*Severity*|Filter by problem severity. By default problems of all severities are displayed. Problems are displayed if not suppressed.|
|*Status*|Filter by host status.|
|*Tags*|Filter by host tag name and value. Hosts can be filtered by host-level tags as well as tags from all linked templates, including nested templates.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set. Tag name matching is always case-sensitive.<br>There are several operators available for each condition:<br>**Exists** - include the specified tag names<br>**Equals** - include the specified tag names and values (case-sensitive)<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive)<br>**Does not exist** - exclude the specified tag names<br>**Does not equal** - exclude the specified tag names and values (case-sensitive)<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive)<br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition<br>**Or** - enough if one condition is met|
|*Show hosts in maintenance*|Mark the checkbox to display hosts that are in maintenance (displayed by default).|
|*Show suppressed problems*|Mark the checkbox to display problems that would otherwise be suppressed (not shown) because of host maintenance or single [problem suppression](/manual/acknowledgment/suppression).|

##### Saving filter

Favorite filter settings can be saved as tabs and then quickly accessed by 
clicking on the respective tab above the filter.

See more details about [saving filters](/manual/web_interface/frontend_sections/monitoring/problems#tabs_for_favorite_filters).

[comment]: # ({/407ea1e6-159cadac})
