[comment]: # ({cfb0cfd3-000d2902})
# 4 Proxies

[comment]: # ({/cfb0cfd3-000d2902})

[comment]: # ({8d3d73d6-6100a7eb})
#### Overview

In the *Administration → Proxies* section proxies for [distributed monitoring](/manual/distributed_monitoring) can be
configured in the Zabbix frontend.

[comment]: # ({/8d3d73d6-6100a7eb})

[comment]: # ({0fb3bafe-d8b90929})
#### Proxies

A listing of existing proxies with their details is displayed.

![](../../../../../assets/en/manual/web_interface/proxies.png){width="600"}

Displayed data:

|Column|Description|
|--|--------|
|*Name*|Name of the proxy.<br>Clicking on the proxy name opens the proxy [configuration form](/manual/distributed_monitoring/proxies#configuration).<br>If the proxy belongs to a proxy group, the group name is displayed before the proxy name as a gray link. Clicking on the group name opens the proxy group [configuration form](/manual/distributed_monitoring/proxies/ha#configuring-a-proxy-group).|
|*Mode*|Proxy mode - *Active* or *Passive*.|
|*Encryption*|Encryption status for connections from the proxy:<br>**None** - no encryption;<br>**PSK** - using pre-shared key;<br>**Cert** - using certificate.|
|*State*|State of the proxy:<br>**Unknown** - proxy was created while Zabbix server was down, or server has not yet updated the state;<br>**Online** - proxy has communicated with Zabbix server (passive proxy responded to server request; active proxy sent request) within the failover period;<br>**Offline** - proxy has not communicated with Zabbix server within the failover period.|
|*Version*|Proxy version (three digit version number). If proxy is outdated or unsupported, version number is highlighted (red) and info status icon (yellow or red) is displayed. Hover over the icon for details.|
|*Last seen (age)*|The time when the proxy was last seen by the server.|
|*Item count*|The number of enabled items on enabled hosts assigned to the proxy.|
|*Required vps*|Required proxy performance (the number of values that need to be collected per second).|
|*Hosts*|Count of enabled hosts assigned to the proxy and a list of hosts monitored by the proxy.<br>Clicking on the host name opens the host configuration form.|

To configure a new proxy, click on the *Create proxy* button in the top right-hand corner.

[comment]: # ({/0fb3bafe-d8b90929})

[comment]: # ({d3e4ada9-1079c528})
##### Mass editing options

Buttons below the list offer some mass-editing options:

-   *Refresh configuration* - refresh configuration of the proxies;
-   *Enable hosts* - change the status of hosts monitored by the proxy to *Monitored*;
-   *Disable hosts* - change the status of hosts monitored by the proxy to *Not monitored*;
-   *Delete* - delete the proxies.

To use these options, mark the checkboxes before the respective proxies, then click on the required button.

[comment]: # ({/d3e4ada9-1079c528})

[comment]: # ({57e13861-de1da12a})
##### Using filter

You can use the filter to display only the proxies you are interested in. For better search performance, data is
searched with macros unresolved.

The *Filter* link is available above the list of proxies. If you click on it, a filter becomes available where you can
filter proxies by name, mode and version. Note that the filter option *Outdated* displays both outdated (partially
supported) and unsupported proxies.

![](../../../../../assets/en/manual/web_interface/proxies_filter1.png){width="600"}

[comment]: # ({/57e13861-de1da12a})
