[comment]: # ({4eeeebad-150822ec})
# 2 Proxy load balancing and high availability

[comment]: # ({/4eeeebad-150822ec})

[comment]: # ({c68d32c6-9db44722})
#### Overview

Zabbix proxies can be organized into proxy groups to enable proxy load balancing and high availability.

Proxy load balancing and high availability is the automatic redistribution of hosts between proxies within a proxy group:

-   If a proxy goes offline, its hosts will be moved to other proxies, thus maintaining high proxy availability.
-   If a proxy has a much higher/lower number of hosts than other proxies, its hosts will be moved to other proxies to balance proxy load.

Host redistribution works only between proxies in a group that meet the following conditions:

-   Proxies are running Zabbix 7.0 or later.
-   [Proxy version](/manual/appendix/compatibility#supported-zabbix-proxies) matches Zabbix server version. If using Zabbix agent (passive), proxy version must match agent version. Active agents only require Zabbix 7.0 or later.
-   The proxy group has an [online state](/manual/web_interface/frontend_sections/administration/proxy_groups).
-   Hosts are configured to be [monitored by](/manual/config/hosts/host#configuration) a proxy group rather than by individual proxies.

::: noteclassic
Proxy group health can be monitored with [internal checks](/manual/config/items/itemtypes/internal#proxy.group.a) by any host assigned to a proxy group.
However, to monitor the health of a single proxy in a group, assign the host to that proxy; otherwise, results may be inconsistent.
:::

[comment]: # ({/c68d32c6-9db44722})

[comment]: # ({ca1e24c8-1abf84b3})
#### Host redistribution

Proxy load balancing and high availability is managed by Zabbix server via the [proxy group manager](/manual/concepts/server#server-process-types-and-threads), which continuously monitors the state of all proxies in each proxy group and their host distribution.

Proxy high availability within a group is ensured via proxy failover: when a proxy goes offline, its hosts are immediately redistributed to other proxies.
Proxy load balancing also occurs, as hosts are reassigned to proxies with the fewest assigned hosts.

Additionally, proxy load balancing is triggered when proxy host count differs from the group average by at least 10 hosts and a factor of 2 (host excess or host deficit).
If the imbalance persists after a grace period (10 x [failover delay](#configuring-a-proxy-group)), the proxy group is queued for host redistribution.

The proxy group manager redistributes hosts using the following logic:

1. Calculate the average number of hosts per proxy.
2. For proxies with host excess—move the excess hosts to the unassigned pool of proxies.
3. For proxies with host deficit—calculate how many hosts are needed to reach balance.
4. Remove the required number of hosts from proxies with the most hosts.
5. Move unassigned hosts to proxies with the fewest hosts.

Examples of host redistribution:

|Hosts on proxy|Group average|Host reassignment|
|-|-|-|
|100|50|Yes|
|60|50|No|
|40|50|No|
|25|50|Yes|
|15|5|Yes|
|10|5|No|

::: noteimportant
Having fewer than 10 hosts [monitored by](/manual/config/hosts/host#configuration) a proxy group may lead to uneven host distribution among proxies in the group.
:::

[comment]: # ({/ca1e24c8-1abf84b3})

[comment]: # ({2b8d98b7-ffeb9a46})
#### Configuring a proxy group

To configure a proxy group in Zabbix frontend:

1. Go to *Administration > Proxy groups*
2. Click *Create proxy group*

![](../../../../assets/en/manual/distributed_monitoring/proxy_group.png){width="600"}

|Parameter|Description|
|--|--------|
|*Name*|Name of the proxy group.|
|*Failover period*|Period in seconds during which a proxy in the proxy group must communicate with Zabbix server to be considered online (default: 1m; range: 10s–15m). If the proxy does not communicate within this period, the proxy state is changed to *Offline*, and its hosts are immediately redistributed to other proxies. Proxy load balancing begins after 10 x this period.<br>Supports time suffixes (e.g., 30s, 1m) and user macros.|
|*Minimum number of proxies*|Minimum number of [online proxies](/manual/web_interface/frontend_sections/administration/proxies) required to keep the [proxy group online](/manual/web_interface/frontend_sections/administration/proxy_groups) (default: 1; range: 1–1000).<br>Supports user macros.<br><br>This value should be less than the total number of proxies in the group. For example, in a group of 10 proxies, setting the minimum to 10 will cause the group to go offline if any proxy fails. Note that online proxies in an offline group continue to function normally, but load balancing/high availability will not take place.|
|*Description*|Description of the proxy group.|
|*Proxies*|Displays a list of up to five proxies (as links or in plain text, depending on user permissions to proxies) when editing a group with proxies.|

[comment]: # ({/2b8d98b7-ffeb9a46})

[comment]: # ({05d503b6-e520307a})
#### Configuring proxy load balancing

To use proxy load balancing, you need to configure a proxy group in Zabbix frontend (see above) and make sure that hosts are [monitored by](/manual/config/hosts/host#configuration) a proxy group, not individual proxies (you may use host [mass update](/manual/config/hosts/hostupdate) to move hosts from proxies to the proxy group).

If using Zabbix agent, also configure it as follows:

-   For [passive checks](/manual/appendix/items/activepassive), list all proxy group proxies in the [Server](/manual/appendix/config/zabbix_agentd#server) parameter.
-   For [active checks](/manual/appendix/items/activepassive), it's recommended to list all proxy group proxies or Zabbix server in the [ServerActive](/manual/appendix/config/zabbix_agentd#serveractive) parameter.
    Note that only Zabbix agent 7.0 (or later) will work with proxy groups in its active mode.

If the `ServerActive` parameter includes only one proxy from a proxy group (or Zabbix server), the agent will still be able to connect to the correct proxy.
When the agent service starts and connects to the specified proxy, the agent will receive and cache the full list of proxy IPs and their current load within the group.
Then, active checks will be redirected to the correct online proxy for the host, based on the current proxy-host assignment within the proxy group.

::: notewarning
Having only a single proxy specified in Zabbix agent `ServerActive` parameter may lead to lost monitoring data if the agent is started/rebooted while the specified proxy is offline.
:::

::: noteclassic
When using [Zabbix sender](/manual/concepts/sender), data requests are also redirected to the correct online proxy for the host, based on the current proxy-host assignment within the proxy group.
However, if you're sending values of multiple hosts from an input file, use the [`-g` option](/manpages/zabbix_sender) to prevent sending data to the wrong proxy.
:::

Zabbix agent must also be able to connect to all proxies in the proxy group through the firewall.
Otherwise, active checks may hang or fail during redirection or failover. For example:

-   During active checks, a proxy may redirect the agent to another proxy. If that proxy is blocked by a firewall, the communication will hang while waiting for a response.
-   In stable high-availability setups without recent rebalancing, agents may never contact backup proxies. If firewall rules changed and weren't tested, failover may fail.

[comment]: # ({/05d503b6-e520307a})

[comment]: # ({2ad23a4a-61149717})
##### Testing proxy load balancing

To test proxy load balancing:

1. Configure a proxy group.
2. Make sure that the proxy group has an [online state](/manual/web_interface/frontend_sections/administration/proxy_groups).
3. Make sure that hosts are [monitored by](/manual/config/hosts/host#configuration) a proxy group, not individual proxies (you may use host [mass update](/manual/config/hosts/hostupdate) to move hosts from proxies to the proxy group).
4. Wait a few seconds for the configuration update and host distribution among proxies in the proxy group. Observe the change by refreshing the host list in *Administration* > [*Proxies*](/manual/web_interface/frontend_sections/administration/proxies).

[comment]: # ({/2ad23a4a-61149717})

[comment]: # ({541e455e-9e4321d3})
##### Important notes

-   [SNMP traps](/manual/config/items/itemtypes/snmptrap) are not supported by proxies in proxy group.
-   Checks that depend on external configuration (e.g., scripts for [external checks](/manual/config/items/itemtypes/external) or ODBC configuration for [database checks](/manual/config/items/itemtypes/odbc_checks)) must have the same configuration on all proxies in proxy group.
-   [Database checks](/manual/config/items/itemtypes/odbc_checks) require extended permissions on the database object/server.
-   VMware hosts [monitored by](/manual/config/hosts/host#configuration) a proxy group will be randomly spread between proxies in the group. This causes each proxy to cache all VMware data, resulting in additional load on vCenter.
-   Hosts created based on autoregistration data from a proxy in a proxy group are set to be [monitored by](/manual/config/hosts/host#configuration) that proxy group. However, hosts created based on network discovery data from a proxy in a proxy group are set to be [monitored by](/manual/config/hosts/host#configuration) that proxy.

[comment]: # ({/541e455e-9e4321d3})
