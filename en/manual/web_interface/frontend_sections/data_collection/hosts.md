[comment]: # ({8b893994-ae6d2ebd})
# 4 Hosts

[comment]: # ({/8b893994-ae6d2ebd})

[comment]: # ({95ab6c29-a0b0a26b})
#### Overview

In the *Data collection → Hosts* section users can configure and maintain
hosts.

A listing of existing hosts with their details is displayed.

![](../../../../../assets/en/manual/web_interface/frontend_sections/configuration/hosts.png){width="600"}

Displayed data:

|Column|Description|
|--|--------|
|*Name*|Name of the host.<br>Clicking on the host name opens the host [configuration form](/manual/config/hosts/host#configuration).<br>An orange wrench icon ![](../../../../../assets/en/manual/web_interface/frontend_sections/configuration/maintenance_wrench_icon.png) after the host name indicates that this host is in maintenance. Maintenance details are displayed when the mouse pointer is positioned on the icon.|
|*Entities (Items, Triggers, Graphs, Discovery, Web)*|Clicking on the entity name will display items, triggers, etc., of the host.<br>The number of the respective entities is displayed in gray.|
|*Interface*|The main interface of the host is displayed.|
|*Proxy*|Assigned proxies are displayed in this column:<br><Proxy name> - host is monitored by standalone proxy (even if the proxy is part of proxy group);<br><Proxy group name: proxy name> - host is monitored by proxy group, and Zabbix server has assigned a proxy to monitor the host;<br><Proxy group name> - host is monitored by proxy group without any proxies, or if Zabbix server has not assigned a proxy to monitor the host;<br>Nothing - host is not monitored by either proxy or proxy group.<br>This column is only displayed if the *Monitored by* filter option is set to 'Any', 'Proxy', or 'Proxy group'.|
|*Templates*|The templates linked to the host are displayed.<br>If other templates are contained in the linked template, those are displayed in parentheses, separated by a comma.<br>Clicking on a template name will open its configuration form.|
|*Status*|Host status is displayed - *Enabled* or *Disabled*.<br>By clicking on the status you can change it manually.<br>Discovered hosts that have been lost are marked with an info icon. The tooltip text provides details on their status.|
|*Availability*|Host availability per configured interface is displayed.<br><br>Availability icons represent host interface current status on Zabbix server. Therefore, if you disable a host in the frontend, its availability will update after Zabbix server has synchronized the configuration changes. Similarly, if you enable a host, its availability will update after Zabbix server has synchronized the configuration changes and polled the host.<br><br>Availability icons represent only those interface types (Agent, SNMP, IPMI, JMX) that are configured.<br>Hovering over the icon displays a pop-up with a list of all interfaces of the same type with details, status, and errors. For Agent interface, the pop-up displays interfaces (passive) and active checks. If a host has active checks only, the Agent interface icon is displayed even if the host does not have an Agent interface configured.<br>The column is empty for hosts with no interfaces.<br><br>The status of a single host interface is determined by the connection between an enabled item using the interface and the host. The status can be:<br>**Available** - the connection to the host was successful;<br>**Not available** - the connection to the host was unsuccessful (timeout, firewall issues, etc.);<br>**Unknown** - the connection to the host has not been attempted or the result is unknown.<br>For additional details on how Zabbix server determines interface status, see [Unknown interface status](#unknown-interface-status) and [Unreachable/unavailable host interface settings](/manual/appendix/items/unreachability).<br><br>The status of all host interfaces of a single type (Agent, SNMP, IPMI, JMX) is determined by those interfaces that are used by at least one enabled item. The status is indicated by the icon color:<br>**Green** - all interfaces are available;<br>**Yellow** - at least one interface is not available, and at least one is available or unknown;<br>**Red** - all interfaces are not available;<br>**Gray** - at least one interface is unknown, but none are not available.<br>Before Zabbix 7.0.10, this status is determined by all interfaces of the same type, regardless of whether any items use them.<br><br>**Active check availability.** If at least one active check is enabled on the host, active checks also affect the total Agent interface availability as described above. To determine active check availability, heartbeat messages are sent in the agent active check thread. The frequency of heartbeat messages is controlled by the `HeartbeatFrequency` parameter in Zabbix [agent](/manual/appendix/config/zabbix_agentd) or [agent 2](/manual/appendix/config/zabbix_agent2) configuration (default 60 seconds, range 0-3600). Active checks are considered not available when the active check heartbeat is older than 2 x HeartbeatFrequency seconds.<br>**Note:** Zabbix agents older than version 6.2.x do not send active check heartbeats, so the availability of their hosts remains unknown.|
|*Agent encryption*|Encryption status for connections to the host is displayed:<br>**None** - no encryption;<br>**PSK** - using pre-shared key;<br>**Cert** - using certificate.|
|*Info*|Error information (if any) regarding the host is displayed.|
|*Tags*|[Tags](/manual/config/tagging) of the host with macros unresolved.|

To configure a new host, click on the *Create host* button in the top
right-hand corner. To import a host from a YAML, XML, or JSON file,
click on the *Import* button in the top right-hand corner.

[comment]: # ({/95ab6c29-a0b0a26b})

[comment]: # ({ad432734-979498d5})
##### Mass editing options

Buttons below the list offer some mass editing options:

-   *Enable* - change host status to *Monitored*;
-   *Disable* - change host status to *Not monitored*;
-   *Export* - export the hosts to a YAML, XML or JSON file;
-   *Mass update* - [update several properties](/manual/config/hosts/hostupdate) for a number of hosts at once;
-   *Delete* - delete the hosts.

To use these options, mark the checkboxes before the respective hosts,
then click on the required button.

[comment]: # ({/ad432734-979498d5})

[comment]: # ({773b4ac0-caf065ae})
#### Using filter

You can use the filter to display only the hosts you are interested in.
For better search performance, data is searched with macros unresolved.

The *Filter* icon is available at the top right corner.
Clicking on it will open a filter where you can specify the desired filtering criteria.

![](../../../../../assets/en/manual/web_interface/host_filter.png){width="600"}

|Parameter|Description|
|--|--------|
|*Host groups*|Filter by one or more host groups.<br>Specifying a parent host group implicitly selects all nested host groups.|
|*Templates*|Filter by linked templates.|
|*Name*|Filter by visible host name.|
|*DNS*|Filter by DNS name.|
|*IP*|Filter by IP address.|
|*Port*|Filter by port number.|
|*Status*|Filter by host status.|
|*Monitored by*|Filter hosts that are monitored by Zabbix server, proxy, or proxy group.|
|*Proxies*|Filter hosts that are monitored by the proxies specified here. This field is only available if "Proxy" is selected in the *Monitored by* field.|
|*Proxy groups*|Filter hosts that are monitored by the proxy groups specified here. This field is only available if "Proxy group" is selected in the *Monitored by* field.|
|*Tags*|Filter by host tag name and value.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set. Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.|

[comment]: # ({/773b4ac0-caf065ae})

[comment]: # ({175885ca-4dfcee51})
#### Unknown interface status

Zabbix server displays the "Unknown" status for a host interface (Agent, SNMP, IPMI, JMX) in the following cases:

-   Host is disabled.
-   Host is set to be monitored by proxy, different proxy, or server if it was previously monitored by proxy.
-   Host is monitored by a proxy that appears to be offline (no updates received from the proxy during the maximum heartbeat interval - 1 hour).
-   All host items with that interface type are disabled.
-   No pollers for that interface type have been configured (for example, the [`StartAgentPollers`](/manual/appendix/config/zabbix_server#startagentpollers) or [`StartSNMPPollers`](/manual/appendix/config/zabbix_server#startsnmppollers) server configuration parameter is set to `0`).

Interface availability is set to "Unknown" after Zabbix server configuration cache synchronization.

Interface availability (Available/Not available) on hosts monitored by proxies is restored after proxy configuration cache synchronization.

[comment]: # ({/175885ca-4dfcee51})
