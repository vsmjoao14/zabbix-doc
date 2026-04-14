[comment]: # ({fe1b9b49-06931244})
# 5 What's new in Zabbix 7.0.0

See [breaking changes](/manual/installation/upgrade_notes_700#breaking_changes) for this version.

[comment]: # ({/fe1b9b49-06931244})

[comment]: # ({1369ca37-e6d7d286})

#### AGPL-3.0 license

Zabbix software is now is written and distributed under the AGPL-3.0 license (previously GPL v2.0 license).

[comment]: # ({/1369ca37-e6d7d286})

[comment]: # ({b5a47df9-841b1f6a})

#### Software update check

A software update check is now added by default to new and existing installations - Zabbix frontend will communicate to the public Zabbix endpoint to check for updates.

The news about available Zabbix software updates are displayed in *Reports* -> *[System information](/manual/web_interface/frontend_sections/reports/status_of_zabbix)* and (optionally) in the *System Information* dashboard [widget](/manual/web_interface/frontend_sections/dashboards/widgets/system).

![](../../../assets/en/manual/introduction/software_updates_available.png)

You can disable the software update check by setting AllowSoftwareUpdateCheck=0 in server [configuration](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck).

[comment]: # ({/b5a47df9-841b1f6a})

[comment]: # ({5bf0a6c4-97d0a305})

#### Asynchronous pollers

New poller processes have been added capable of executing multiple checks at the same time:

-   `agent poller`
-   `http agent poller`
-   `snmp poller` (for `walk[OID]` and `get[OID]` items)

These pollers are asynchronous - they are capable of starting new checks without the need to wait for a response, with concurrency that is configurable up to 1000 concurrent checks.

Asynchronous pollers have been developed because, in comparison, the synchronous poller processes can execute only one check at the same time and most of their time is spent on waiting for the response.
Thus the efficiency could be increased by starting new parallel checks while waiting for network response, and the new pollers do that.

You can start asynchronous agent pollers by modifying the value of [StartAgentPollers](/manual/appendix/config/zabbix_server#startagentpollers) - a new server/proxy parameter.
HTTP agent pollers can be started by modifying [StartHTTPAgentPollers](/manual/appendix/config/zabbix_server#starthttpagentpollers) respectively.
SNMP pollers can be started by modifying [StartSNMPPollers](/manual/appendix/config/zabbix_server#startsnmppollers) respectively.

The maximum concurrency for asynchronous pollers (agent, HTTP agent and SNMP) is defined by [MaxConcurrentChecksPerPoller](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller).

Note that after the upgrade all agent, HTTP agent and SNMP `walk[OID]` checks will be moved to asynchronous pollers.

As part of the development, the persistent connections cURL feature has been added to HTTP agent checks.

[comment]: # ({/5bf0a6c4-97d0a305})

[comment]: # ({10e0e7e7-4b158be3})
#### Browser monitoring

A new item type - [Browser item](/manual/config/items/itemtypes/browser) - has been added to Zabbix, enabling the monitoring of complex websites and web applications using a browser.
Browser items allow the execution of user-defined JavaScript code to simulate browser-related actions such as clicking, entering text, navigating through web pages, etc.

This item collects data over HTTP/HTTPS and partially implements the W3C WebDriver standard with Selenium Server or a plain WebDriver (for example, ChromeDriver) as a testing endpoint.

Note that the support of Browser items is currently experimental.

Additionally, this feature adds the *Website by Browser* template and new elements to configuration export/import, Zabbix server/proxy configuration files, timeouts, and the `zabbix_js` command-line utility.
For more information, see [Upgrade notes to 7.0.0](/manual/installation/upgrade_notes_700#browser-items).

[comment]: # ({/10e0e7e7-4b158be3})

[comment]: # ({ca2ee204-b2e36c4c})

#### Proxy load balancing and high availability

Proxy load balancing is implemented by introducing proxy groups in Zabbix. Proxy groups provide automatic distribution of hosts between proxies, proxy load re-balancing and high availability - when a proxy goes offline, its hosts are immediately distributed among other proxies in the group.

For more information, see [proxy load balancing and high availability](/manual/distributed_monitoring/proxies/ha).

[comment]: # ({/ca2ee204-b2e36c4c})

[comment]: # ({471e453a-9b936dd4})

#### Proxy memory buffer

A memory buffer has been developed for Zabbix proxy. The memory buffer allows to store new data (item values, network discovery, host autoregistration) 
in the buffer and upload to Zabbix server without accessing the database.

In installations before Zabbix 7.0 the collected data was stored in the database before uploading to Zabbix server. For these installations 
this remains the default behavior after the upgrade.

For optimized performance, it is recommended to configure the use of memory buffer on the proxy. This is possible by modifying the 
value of [ProxyBufferMode](/manual/appendix/config/zabbix_proxy#proxybuffermode) from "disk" (hardcoded default for existing installations) 
to "hybrid" (recommended) or "memory". It is also required to set the memory buffer size ([ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize) parameter).

In hybrid mode the buffer is protected from data loss by flushing unsent data to the database if the proxy is stopped, 
the buffer is full or data too old. When all values have been flushed into database, the proxy goes back to using memory buffer.

In memory mode, the memory buffer will be used, however, there is no protection against data loss. If the proxy is stopped, or 
the memory gets overfilled, the unsent data will be dropped.

The hybrid mode (ProxyBufferMode=hybrid) is applied to all new installations since Zabbix 7.0.

Additional parameters such as [ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize) and [ProxyMemoryBufferAge](/manual/appendix/config/zabbix_proxy#proxymemorybufferage) 
define the memory buffer size and the maximum age of data in the buffer, respectively.

New internal items [have been added](#internal_items) to monitor the proxy memory buffer.

[comment]: # ({/471e453a-9b936dd4})

[comment]: # ({c0926048-27638cdc})

#### JIT user provisioning

Previously provisioned users were limited only to the media created during provisioning without the flexibility of editing such properties as working hours or severities.

Now more flexibility is available for provisioned users in Zabbix:

-    provisioned [user media](/manual/web_interface/user_profile#user-profile) can be disabled/enabled;
-    provisioned user [media fields](/manual/config/notifications/media#user-media) such as *When active*, *Use if severity* and *Enabled* can be manually edited;
-    additional user media can be added (for example, additional email addresses) for provisioned users manually;
-    manually added user media can be deleted (provisioned user media cannot).

Additionally, when configuring user media mapping for provisioning such fields as *When active*, *Use if severity* and *Enabled* are now available. Note that changes to user media type mapping form will take effect only for new media created during provisioning.

[comment]: # ({/c0926048-27638cdc})

[comment]: # ({dbef167c-a57b5855})
#### Configurable timeouts per item

Timeout configuration per item is now available for more item types (see [supported](/manual/web_interface/frontend_sections/administration/general#timeouts) item types).
In addition to setting the timeout values on the item level, it is possible to define [global](/manual/web_interface/frontend_sections/administration/general#timeouts) and [proxy](/manual/distributed_monitoring/proxies#adding-proxies) timeouts for various item types.

Timeouts configured on the item level have the highest priority.
By default, global timeouts are applied to all items; however, if proxy timeouts are set, they will override the global ones.

[comment]: # ({/dbef167c-a57b5855})

[comment]: # ({1e9b6509-94d096cc})

#### Oracle DB deprecated

The support for Oracle as a backend database has been deprecated 
and is expected to be completely removed in future versions.

[comment]: # ({/1e9b6509-94d096cc})

[comment]: # ({7bee2255-9440e6b7})
#### JSON protocol for passive agent checks

A JSON-based protocol for [passive agent checks](/manual/appendix/items/activepassive#passive-checks) has been implemented. 

For compatibility with older agents, a failover to the old plaintext protocol has been added. If the agent returns "ZBX_NOTSUPPORTED", Zabbix will cache the interface as old protocol and retry the check by sending only the plaintext item key.

[Zabbix get](/manual/concepts/get) can now be run with a new option `-P --protocol <value>` where "value" is either: 

-   auto - connect using JSON protocol, fall back and retry with plaintext protocol (default); 
-   json - connect using JSON protocol key; 
-   plaintext - connect using plaintext protocol where just the item key is sent.

If an item key is not supported, Zabbix get will return the exit code `1`.

[comment]: # ({/7bee2255-9440e6b7})

[comment]: # ({27136e42-af4e27b1})

#### Unified agent/agent2 protocols

Zabbix agent and agent 2 protocols have been unified by switching Zabbix agent to Zabbix agent 2 protocol. The difference between Zabbix agent and Zabbix agent 2 requests/responses is expressed by the "variant" tag value ("1" - Zabbix agent, "2" - Zabbix agent 2).

See also: [Passive and active agent checks](/manual/appendix/items/activepassive).

[comment]: # ({/27136e42-af4e27b1})

[comment]: # ({ba0aa7e1-63df8d4e})

#### Flexible/scheduling interval support in active checks

Flexible/scheduling intervals are now supported in active checks by both Zabbix agent and Zabbix agent 2 (previously only Zabbix agent 2).

[comment]: # ({/ba0aa7e1-63df8d4e})

[comment]: # ({a5194562-d7df9729})

#### Automatic disabling of lost resources

Resources that are no longer discovered by low-level discovery now can be disabled automatically. They can be disabled immediately, after a specified time period or never (see the new *Disable lost resources* parameter in the discovery rule [configuration](/manual/discovery/low_level_discovery#discovery-rule)).

Lost resources (hosts, items, triggers) are marked by an icon in the info column. The tooltip text provides details on their status.

Within the same development the *Keep lost resources period* parameter was renamed to *Delete lost resources* with options to delete immediately, after a specified time period or never.

![](../../../assets/en/manual/introduction/disable_lost_resources.png)

[comment]: # ({/a5194562-d7df9729})

[comment]: # ({2b37122d-eadcd154})
#### Sending data to Zabbix server via Zabbix API

Previously sending specific data to Zabbix server was possible using the [Zabbix sender](/manual/concepts/sender) utility or by implementing a custom JSON-based [communication protocol](/manual/appendix/protocols/zabbix_sender) similar to that used in Zabbix sender.

Now it is also possible to send data to Zabbix server via HTTP protocol using the [`history.push`](/manual/api/reference/history/push) API method.
Note that receiving sent data requires a configured [trapper item](/manual/config/items/itemtypes/trapper) or an [HTTP agent item](/manual/config/items/itemtypes/http) (with trapping enabled).

In addition, [correct](/manual/config/items/itemtypes/trapper#sending-data) `history.push` operations are recorded in *Reports* → [*Audit log*](/manual/web_interface/frontend_sections/reports/audit_log) that has additional filtering options (a new *Push* action and *History* resource),
and the `history.push` API method is also available in the *Allow/Deny list* of API methods when [configuring a user role](/manual/web_interface/frontend_sections/users/user_roles#configuration).

[comment]: # ({/2b37122d-eadcd154})

[comment]: # ({a47f1530-121b0be1})
## Scripts

[comment]: # ({/a47f1530-121b0be1})

[comment]: # ({c9ce1ec2-5f91b819})
#### Script execution on active agents

It is now possible to execute [scripts](/manual/web_interface/frontend_sections/alerts/scripts) on agents operating in active mode.
Once the script execution is triggered by action [operation](/manual/config/notifications/action/operation) or manual script execution, the command is included in active check configuration and executed once the active agent receives it. 

Manual scripts are sent to the active agent along with the server/proxy timeout for script execution. Please increase the default [server](/manual/appendix/config/zabbix_server#timeout)/[proxy](/manual/appendix/config/zabbix_proxy#timeout) timeout for script execution. 
The timeout must be higher than the active check refresh frequency, otherwise the timeout is exceeded before the active agent receives the script and is able to return the result.

Note that older active agents ignore any remote commands included in the active checks configuration.
For more information, see [*Passive and active agent checks*](/manual/appendix/items/activepassive#active-checks).

[comment]: # ({/c9ce1ec2-5f91b819})

[comment]: # ({c1af4b5b-2dc5d628})
#### Manual user input for scripts

Manual user input for frontend scripts allows to supply a custom parameter on each execution of the script. This saves the necessity to create multiple similar user scripts with only a single parameter difference.

For example, you may want to supply a different integer or a different URL address to the script during execution.

To enable manual user input:

-   use the {MANUALINPUT} macro in the script (commands, script, script parameter) where required; or in the URL field of URL scripts;
-   in [advanced script configuration](/manual/web_interface/frontend_sections/alerts/scripts#advanced-configuration), enable manual user input and configure input options:

![](../../../assets/en/manual/web_interface/script_advanced.png){width="600"}

With user input enabled, before script execution, a *Manual input* popup will appear to the user asking to supply a custom value. The supplied value will replace {MANUALINPUT} in the script.

Depending on the configuration, the user will be asked to enter a string value or select the value from a dropdown of pre-determined options.

![](../../../assets/en/manual/web_interface/manual_input_field.png)

[comment]: # ({/c1af4b5b-2dc5d628})

[comment]: # ({48afa8b9-c841a89c})
## Performance

[comment]: # ({/48afa8b9-c841a89c})

[comment]: # ({110d4cbb-b2c6c0d0})
#### Faster reaction to host maintenance period update

Previously maintenances were recalculated only every minute causing a possible latency of up to 60 seconds for starting or stopping a maintenance period. 

Now maintenances are still recalculated every minute or as soon as the configuration cache is reloaded if there are changes to the maintenance period. 

Every second the timer process checks if any maintenances must be started/stopped based on whether there are changes to the [maintenance periods](/manual/maintenance#maintenance-periods) after the configuration update. Thus the speed of starting/stopping maintenance periods depends on the configuration [update interval](/manual/appendix/config/zabbix_server#cacheupdatefrequency) (10 seconds by default). Note that maintenance period changes do not include *Active since/Active till* settings. Also, if a host/host group is added to an existing active maintenance period, the changes will only be activated by the timer process at the start of next minute.

[comment]: # ({/110d4cbb-b2c6c0d0})

[comment]: # ({3213a310-c89a59ae})
#### Faster permission checks

Permission checks have been made much faster by introducing several intermediary tables for checking non-privileged user permissions.

These tables keep hashes (SHA-256) of user group sets and host group sets for each user/host respectively. Additionally, there is a permission table storing only the accessible combinations of users and hosts, specified by the hash IDs.

This improvement makes the loading of permission-heavy frontend pages (i.e. hosts, problems) much faster. Note that hashes and permissions are not calculated for Super-admin users.

[comment]: # ({/3213a310-c89a59ae})

[comment]: # ({997b9b9f-5baeed35})
#### Faster trigger action execution

[Trigger action](/manual/config/notifications/action) operation, recovery operation and update operation execution on Zabbix server now occurs immediately (less than 100 milliseconds) after a trigger status change, whereas previously users could experience up to 4 seconds of latency.

The reduction in latency is made possible by implementing interprocess communication (IPC) mechanisms between multiple [processes](/manual/concepts/server#server-process-types-and-threads) (escalator and its escalation‐dispatch module, escalator and alerter, preprocessing manager and history syncer).

[comment]: # ({/997b9b9f-5baeed35})

[comment]: # ({847bba2a-46e18075})
## Widgets

Several new widgets have been added in the new version, while the available functionality in others has been enhanced. Additionally, dashboard widgets can now connect and communicate with each other, making widgets and dashboards more dynamic.

[comment]: # ({/847bba2a-46e18075})

[comment]: # ({7e519554-5a376217})
#### Gauge

A *Gauge* widget has been added to [dashboard widgets](/manual/web_interface/frontend_sections/dashboards/widgets), allowing to display the value of a single item as a gauge.
For more information, see [*Gauge*](/manual/web_interface/frontend_sections/dashboards/widgets/gauge).

![](../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge.png){width="600"}

[comment]: # ({/7e519554-5a376217})

[comment]: # ({837bc7c7-0b13d791})

#### Pie chart

A *Pie chart* widget has been added to [dashboard widgets](/manual/web_interface/frontend_sections/dashboards/widgets), allowing to display values of selected items as:

-   **pie** chart;
-   **doughnut** chart.

|  |  |
|-|-|
|![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_chart_7_0.png){width="300"}<br>Pie chart.|![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/doughnut_chart_7_0.png){width="300"}<br>Doughnut chart.|

For more information, see [*Pie chart*](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart).

As part of this development, a *Show aggregation function* checkbox has been added to the [graph](/manual/web_interface/frontend_sections/dashboards/widgets/graph#legend) 
widget configuration (in *Legend* tab).

[comment]: # ({/837bc7c7-0b13d791})

[comment]: # ({04e76d46-df4c1615})
#### Honeycomb

A *Honeycomb* widget has been added to [dashboard widgets](/manual/web_interface/frontend_sections/dashboards/widgets), which offers a dynamic and vibrant overview of the monitored network infrastructure and resources, where host groups, such as virtual machines and network devices, along with their respective items, are visually represented as interactive hexagonal cells.
For more information, see [*Honeycomb*](/manual/web_interface/frontend_sections/dashboards/widgets/honeycomb).

![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb.png){width="450"}

[comment]: # ({/04e76d46-df4c1615})

[comment]: # ({6ccba16e-widget})
#### Top triggers

A *Top triggers* widget has been added to [dashboard widgets](/manual/web_interface/frontend_sections/dashboards/widgets),
which allows viewing the triggers with the highest number of problems.

![](../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers.png){width="600"}

For more information, see: [*Top triggers*](/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers).

[comment]: # ({/6ccba16e-widget})

[comment]: # ({272441a3-fca1b0b2})
#### Item history and Plain text

The new *Item history* [dashboard widget](/manual/web_interface/frontend_sections/dashboards/widgets) has replaced the *Plain text* widget, offering several improvements.

Unlike the *Plain Text* widget, which only displayed the latest item data in plain text, the *Item History* widget supports various display options for multiple item types (numeric, character, log, text, and binary).
For example, it can show progress bars or indicators, images for binary data types (useful for [browser items](/manual/config/items/itemtypes/browser)), and highlight text values (useful for [log file monitoring](/manual/config/items/itemtypes/log_items)).

For more information, see [*Item history*](/manual/web_interface/frontend_sections/dashboards/widgets/item_history).
For details about the replacement of the *Plain text* widget, see [Upgrade notes for 7.0.0](/manual/installation/upgrade_notes_700#item-history-and-plain-text-widgets).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history.png){width="600"}

[comment]: # ({/272441a3-fca1b0b2})

[comment]: # ({6aae1374-33acf9d3})
#### Host navigator and Item navigator

*Host navigator* and *Item navigator* widgets have been added to [dashboard widgets](/manual/web_interface/frontend_sections/dashboards/widgets).
These widgets display hosts or items, respectively, based on various filtering and grouping options, and allow to control the information displayed in other widgets based on the selected host or item.
For more information, see [*Host navigator*](/manual/web_interface/frontend_sections/dashboards/widgets/host_navigator) and [*Item navigator*](/manual/web_interface/frontend_sections/dashboards/widgets/item_navigator).

![](../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_item_navigator_control.png){width="600"}

[comment]: # ({/6aae1374-33acf9d3})

[comment]: # ({7a80039d-ccee141a})
#### Communication framework for widgets

Dashboard widgets can now connect and communicate with each other, making widgets and dashboards more dynamic.
Multiple widgets have parameters that enable them to share configuration data between compatible widgets or the dashboard.

This feature introduces the following changes:

-   *Host groups*, *Hosts*, and *Item* parameters allow you to select either the respective entities or a data source providing them.
-   *Enable host selection* parameter has been replaced with the *Override host* parameter, which allows you to select a data source that provides hosts.
-   *Time period* parameter has been added to multiple widgets, which allows you to select a data source that provides a time period.
-   *Map* parameter in *Map* widget allows to select either a map or another widget as a data source for maps.
-   *Graph* parameter in *Graph (classic)* widget allows to select either a graph or another widget as a data source for graphs.

Depending on the widget and its parameters, the data source can be either a compatible widget from the same dashboard or the dashboard itself.
For more information, see [Dashboard widgets](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters).

For changes to stock templates that are shipped with Zabbix, see [Template changes](/manual/installation/template_changes#changes-in-7.0.0).

[comment]: # ({/7a80039d-ccee141a})

[comment]: # ({e9c0b836-6303a631})

#### Time periods for aggregation in item value/top hosts widgets

Time periods now can be configured in the [Item value](/manual/web_interface/frontend_sections/dashboards/widgets/item_value) and [Top hosts](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts) widgets.

It is also now possible to display an aggregated value in the item value widget for the chosen period. The aggregated value can be displayed as: 

- minimum
- maximum
- average
- count
- sum
- first
- last 

These added features are useful for creating data comparison widgets. For example, in one widget you may display the latest value, while in another the average value for a longer period. Or several widgets can be used for side-by-side comparison of aggregated values from various periods in the past.

[comment]: # ({/e9c0b836-6303a631})

[comment]: # ({86ad1ca9-4f802bf8})
#### Expanded widget availability on template dashboards

Previously, on a [template dashboard](/manual/config/templates/template#adding-dashboards), you could create only the following widgets: 
*Clock*, *Graph (classic)*, *Graph prototype*, *Item value*, *Plain text*, *URL*.

Now template dashboards support the creation of all widgets.

[comment]: # ({/86ad1ca9-4f802bf8})

[comment]: # ({25c03974-9ad9011e})
#### Extended sorting in Top hosts widget

Now, besides sorting by *Item value*, it is also possible to set *Host name* or *Text* column as the order column
in *Top hosts* widget.

[comment]: # ({/25c03974-9ad9011e})

[comment]: # ({c2367ee2-b9bcbba7})
#### Increased functionality of Host availability widget

[Host availability](/manual/web_interface/frontend_sections/dashboards/widgets/host_availability) widget now allows
displaying the hosts with *Zabbix agent (active checks)* interface. One more availability status has been added, i.e.,
*Mixed*, which corresponds to the situation when at least one interface is unavailable and at least one is either available
or unknown. Moreover, the possibility to see only the total of hosts,
without breakdown by interfaces, has been introduced.

[comment]: # ({/c2367ee2-b9bcbba7})

[comment]: # ({0fbebb89-72cabdf8})
#### Variable legend size in Graph widget

The *Graph* widget now supports configuring a variable number of [legend](/manual/web_interface/frontend_sections/dashboards/widgets/graph#legend) rows determined by the number of configured items.

[comment]: # ({/0fbebb89-72cabdf8})

[comment]: # ({b2ee3103-cb26bb9f})
## Functions

[comment]: # ({/b2ee3103-cb26bb9f})

[comment]: # ({892a9bb3-7ee034b2})

#### New functions

New functions have been added for use in trigger expressions and calculated items:

-   **[jsonpath()](/manual/appendix/functions/string#jsonpath)** - returns the JSONPath result;
-   **[xmlxpath()](/manual/appendix/functions/string#xmlxpath)** - returns the XML XPath result.

See also: [String functions](/manual/appendix/functions/string)

[comment]: # ({/892a9bb3-7ee034b2})

[comment]: # ({130f3289-45142bff})
#### Updated functions

Several functions have been updated:

-   Aggregate functions now also support non-numeric types for calculation. This may be useful, for example, with the [count](/manual/appendix/functions/aggregate#count) and [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters) functions.
-   The [count](/manual/appendix/functions/aggregate#count) and [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters) aggregate functions support optional parameters *operator* and *pattern*, which can be used to fine-tune item filtering and only count values that match given criteria.
-   All [foreach functions](/manual/appendix/functions/aggregate/foreach) no longer include unsupported items in the count.
-   The function **[last_foreach](/manual/appendix/functions/aggregate/foreach#time-period)**, previously configured to ignore the time period argument, accepts it as an optional parameter.
-   Supported range for values returned by [prediction functions](/manual/appendix/functions/prediction) has been expanded to match the range of double data type.
    Now *timeleft()* function can accept values up to 1.7976931348623158E+308 and *forecast()* function can accept values ranging from -1.7976931348623158E+308 to 1.7976931348623158E+308.

[comment]: # ({/130f3289-45142bff})

[comment]: # ({df7a2c84-0ae19561})
## Items

[comment]: # ({/df7a2c84-0ae19561})

[comment]: # ({ba7b0a44-4ce86d88})

#### Consistent default history storage period

The default period for keeping item history has been made consistent at 31 days in the frontend and in the database. This change affects item, template item and item prototype configuration forms as well as the history storage period override in low-level discovery. 

[comment]: # ({/ba7b0a44-4ce86d88})

[comment]: # ({a6913e68-c10959d6})

#### Floating point values trimmed for integer items

Now, if a floating point value is received for an unsigned integer item, 
the value will be trimmed from the decimal part and saved as an integer. 
Previously a floating point value would make an integer item unsupported.

[comment]: # ({/a6913e68-c10959d6})

[comment]: # ({91b3a434-56f030bc})
#### Counting of lines in Windows event log

A new [`eventlog.count`](/manual/config/items/itemtypes/zabbix_agent/win_keys#eventlog.count) item has been added to Zabbix agent/agent 2 on Windows.
This item returns an integer value with the count of lines in the Windows event log based on the specified parameters.

[comment]: # ({/91b3a434-56f030bc})

[comment]: # ({1bbecc02-e6fef5c1})
#### Asynchronous single-OID SNMP requests

A new [`get[OID]`](/manual/config/items/itemtypes/snmp#step-3) SNMP item has been added allowing to query for a single OID value asynchronously.

[comment]: # ({/1bbecc02-e6fef5c1})

[comment]: # ({156e38b9-1aa37368})
#### Internal items

Internal checks are now handled by a new `internal poller` Zabbix [server](/manual/concepts/server#server-process-types-and-threads)/[proxy](/manual/concepts/proxy#proxy-process-types-and-threads) process.

Internal items have been added to monitor the [proxy memory buffer](#proxy_memory_buffer):

-   [`zabbix[proxy_buffer,buffer,<mode>]`](/manual/config/items/itemtypes/internal#proxy.buffer.mode) - returns the proxy memory buffer usage statistics;
-   [`zabbix[proxy_buffer,state,changes]`](/manual/config/items/itemtypes/internal#proxy.state.changes) - returns the number of state changes between disk/memory buffer modes since start;
-   [`zabbix[proxy_buffer,state,current]`](/manual/config/items/itemtypes/internal#proxy.state.current) - returns the current working state where the new data are being stored.

The following internal items have also been added:

-   [`zabbix[discovery_queue]`](/manual/config/items/itemtypes/internal#discovery.queue) - allows to monitor the number of discovery checks in the queue;
-   [`zabbix[vps,written]`](/manual/config/items/itemtypes/internal#vps) - allows to monitor the total number of history values written to database.

[comment]: # ({/156e38b9-1aa37368})

[comment]: # ({91d36fbd-ecf6fe2d})
#### New and updated agent items

New items have been added to Zabbix agent/agent 2:

-   [`net.dns.perf`](/manual/config/items/itemtypes/zabbix_agent#net.dns.perf) item returns the number of seconds spent waiting for a response from a service, timing the [`net.dns`](/manual/config/items/itemtypes/zabbix_agent#net.dns) item execution.
-   [`net.dns.get`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#net.dns.get) Zabbix agent 2 item returns detailed DNS record information.

The following Zabbix agent/agent 2 items have been updated:

-   [`net.dns`](/manual/config/items/itemtypes/zabbix_agent#net.dns) and [`net.dns.record`](/manual/config/items/itemtypes/zabbix_agent#net.dns.record) items now accept the DNS name in reversed and non-reversed format when performing reverse DNS lookups;
-   [`proc.get`](/manual/config/items/itemtypes/zabbix_agent#proc.get) items in "process" and "summary" mode now also return the PSS (proportional set size) memory on Linux;
-   [`system.sw.packages`](/manual/config/items/itemtypes/zabbix_agent#system.sw.packages) and [`system.sw.packages.get`](/manual/config/items/itemtypes/zabbix_agent#system.sw.packages.get) items are now supported on Gentoo Linux;
-   [`system.hostname`](/manual/config/items/itemtypes/zabbix_agent#system.hostname) item can now return a Fully Qualified Domain Name, if the new *fqdn* option is specified in the **type** parameter;
-   [`wmi.get`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi.get) and [`wmi.getall`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi.getall) items used with Zabbix agent 2 now return JSON with boolean values represented as strings (for example, `"RealTimeProtectionEnabled": "True"` instead of `"RealTimeProtectionEnabled": true` returned previously) to match the output format of these items on Zabbix agent;
-   [`oracle.ts.discovery`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.ts.discovery) Zabbix agent 2 item now returns a new {#CON_NAME} LLD macro with container name;
-   [`oracle.ts.stats`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.ts.stats) Zabbix agent 2 item has a new **conname** parameter to specify the target container name.
    The JSON format of the returned data has been updated.
    When no **tablespace**, **type**, or **conname** is specified in the key parameters, the returned data will include an additional JSON level with the container name, allowing differentiation between containers.

[comment]: # ({/91d36fbd-ecf6fe2d})

[comment]: # ({1b77f433-4bf25641})
#### Simple checks

The [`vmware.eventlog`](/manual/vm_monitoring/vmware_keys#vmware.eventlog) item now supports optional filtering by severity in the third parameter.

The [`vmware.vm.discovery`](/manual/vm_monitoring/vmware_keys#vmware.vm.discovery) item now also [returns](/manual/vm_monitoring/discovery_fields) data on virtual machine network interfaces.
This data can be used to configure custom [host interfaces](/manual/discovery/low_level_discovery/host_prototypes#host-interfaces).

The [`vmware.vm.net.if.discovery`](/manual/vm_monitoring/vmware_keys#vmware.vm.net.if.discovery) item now also [returns](/manual/vm_monitoring/discovery_fields) an array of network interface addresses.

A new **options** parameter has been added to the following items:

-   [`icmpping`](/manual/config/items/itemtypes/simple_checks#icmpping)
-   [`icmppingloss`](/manual/config/items/itemtypes/simple_checks#icmppingloss)
-   [`icmppingsec`](/manual/config/items/itemtypes/simple_checks#icmppingsec)

This parameter can be used to specify whether redirected responses should be treated as target host up or target host down.
See [simple checks](/manual/config/items/itemtypes/simple_checks#supported-simple-checks) for more details.

[comment]: # ({/1b77f433-4bf25641})

[comment]: # ({daa0458e-2769f4cc})

#### Logging of duplicate SNMPv3 Engine IDs

Engine IDs in SNMPv3 are used as unique identifiers of the device. Sometimes Engine IDs are the same in several devices because of misconfiguration or factory settings. As SNMP standards require Engine IDs to be unique, items sharing the same Engine ID become unsupported in Zabbix leading to availability issues with these devices.

To help troubleshoot such issues, information about SNMPv3 devices sharing the same Engine ID will now be logged periodically by Zabbix server. Note that duplicate Engine ID detection works in each SNMP poller separately.

[comment]: # ({/daa0458e-2769f4cc})

[comment]: # ({408b257b-347ec551})
#### Documentation link for each standard item

Each standard item now has a direct link from the frontend to its documentation page.

![](../../../assets/en/manual/introduction/item_helper.png){width="600"}

The links are placed under the question mark icon, when opening the item helper window from the item configuration form (click on *Select* next to the item key field).

[comment]: # ({/408b257b-347ec551})

[comment]: # ({d9b71431-e3bb46e9})
## Preprocessing

[comment]: # ({/d9b71431-e3bb46e9})

[comment]: # ({54ff58de-2b1a8446})

#### Advanced root-cause handling for unsupported item state

Error handling in case of a failure to retrieve an item value (and thus it becoming unsupported) previously lacked the ability to distinguish the reason or runtime stage where the process failed. All errors had to be handled using one and the same option for error handling - either to discard the value, set a specified value or set a specified error message.

It is now possible to match the error message to a regular expression. If the error matches (or does not match) it is possible to specify how the error case should be processed. For example, a specific error message can be "mapped" to a more general case to be matched for and handled by a further preprocessing step, or some intermittent (e.g., network connectivity) issue can be handled differently to a definite failure to acquire the item value.

Multiple *Check for not supported value* preprocessing steps can now be added. Note that there can be only one "any error" matching step at the end of the pipeline probing for unsupported state of the item. If present, it is activated if none of the specific checks (mis)matched the according pattern, or a (modified) error message was carried over - i.e., no "Discard value" or "Set value to" override came into effect.

![](../../../assets/en/manual/config/items/check_unsupported_format_error.png){width="600"}

See also: [Check for not supported value](/manual/config/items/preprocessing#checkunsupported)

[comment]: # ({/54ff58de-2b1a8446})

[comment]: # ({4924cd55-d3a336af})

#### Better usability for preprocessing step mass update

The previous design of the item mass update form was not sufficiently clear if the preprocessing step update 
would add or replace preprocessing steps. In the new design *Replace* and *Remove all* 
radio buttons have been added, making it clear for users what to expect as the result of preprocessing step [mass update](/manual/config/items/itemupdate):

![](../../../assets/en/manual/introduction/item_mass_c_new.png)

[comment]: # ({/4924cd55-d3a336af})

[comment]: # ({d487e933-634a565b})
## Macros

[comment]: # ({/d487e933-634a565b})

[comment]: # ({7bcc33ad-91076bb8})

#### User macros supported in item and item prototype names

User macros are now supported in item names and item prototype names.

Note that user macro support was removed from item/item prototype names in Zabbix 6.0. 
Now it has been restored. It is also now supported to search for item name 
with the macros resolved, which previously was not supported.

The item name with resolved macros is stored in a separate database table (`item_rtname`), which is an extension of the items table. For each record in the items table, a corresponding `item_rtname` record is created (except for item prototypes, discovery rule items and template items). The name with resolved macros is limited to 2048 characters. 

The item name with resolved macros is displayed in all frontend locations except the *Data collection* section.

A new `configuration syncer worker` server process has been added that is responsible for resolving and synchronizing the user macro values in item names.

[comment]: # ({/7bcc33ad-91076bb8})

[comment]: # ({b9607a2b-02f08307})
#### Extended support of macro functions

[Macro functions](/manual/config/macros/macro_functions) are now supported with all types of macros:

-   [Built-in macros](/manual/appendix/macros/supported_by_location)
-   [User macros](/manual/config/macros/user_macros)
-   [Low-level discovery macros](/manual/config/macros/lld_macros)
-   [Expression macros](/manual/config/macros/expression_macros)

Macro functions can be used in all locations supporting the listed macros.
This applies unless explicitly stated that only a macro is expected
(for example, when configuring [host macros](/manual/config/hosts/host#configuration) or low-level discovery rule [filters](/manual/discovery/low_level_discovery#filter)).

[comment]: # ({/b9607a2b-02f08307})

[comment]: # ({7753e43a-0e93afc9})
## Scheduled reports

The [scheduled reports](/manual/config/reports) functionality is no longer experimental.

[comment]: # ({/7753e43a-0e93afc9})

[comment]: # ({c6ce31c2-88627722})

#### Multi-page reporting

For multi-paged dashboards, reports are now returned with all the pages of the dashboard, with each PDF page corresponding to one dashboard page. Previously this functionality was limited to returning only the first dashboard page.

[comment]: # ({/c6ce31c2-88627722})

[comment]: # ({33f7c3df-61d63d70})
## Notifications

[comment]: # ({/33f7c3df-61d63d70})

[comment]: # ({d5447a56-96f53cd0})

#### Tag processing support for internal events

The processing of tags returned by the webhook script is now also supported for [internal events](/manual/config/events/sources#internal-events).

Also, {EVENT.TAGS.\<tag name\>}, {EVENT.TAGS}, {EVENT.TAGSJSON}, {EVENT.RECOVERY.TAGS}, {EVENT.RECOVERY.TAGSJSON} macros are now supported for internal event notifications.

These changes allow to use webhooks for updating or closing an external issue/support ticket by internal event recovery notification.

[comment]: # ({/d5447a56-96f53cd0})

[comment]: # ({58cdb1db-5ee26510})
## Databases

[comment]: # ({/58cdb1db-5ee26510})

[comment]: # ({4b0423db-a76b0180})
#### Auditlog converted to hypertable on TimescaleDB

The `auditlog` table has been converted to hypertable on TimescaleDB in new installations to benefit from automatic partitioning on time (7 days by default) and better performance.

To successfully upgrade existing installations, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

See also: [Supported TimescaleDB versions](/manual/installation/requirements#third-party-external-surrounding-software)

[comment]: # ({/4b0423db-a76b0180})

[comment]: # ({8caa2c93-1510251f})

#### Separate database table for proxies

Proxy records have been moved out of the `hosts` table and are now stored in the new `proxy` table. 

Also, operational data of proxies (such as last access, version, compatibility) have been moved out of the `host_rtdata` table and is now stored in the new `proxy_rtdata` table.

[comment]: # ({/8caa2c93-1510251f})

[comment]: # ({b689cc51-5d44a665})
## Processes

[comment]: # ({/b689cc51-5d44a665})

[comment]: # ({826bb381-e712c0b3})

#### Multithreading

Several changes have been made as part of transitioning to a multithreaded architecture:

-   A new configure parameter has been added: `--with-stacksize`. This parameter allows to override the default thread stack size used by the system (in kilobytes).
-   User macro resolving has been moved from the preprocessing manager to preprocessing workers.

[comment]: # ({/826bb381-e712c0b3})

[comment]: # ({5c791ae3-c315158e})

#### Server environment hardening

It is now possible to restrict some Zabbix functions to harden the security of the server environment:

-    global script execution on Zabbix server can be disabled by setting EnableGlobalScripts=0 in server configuration. For new installations, global script execution on Zabbix server is disabled by default.
-    user HTTP authentication can be disabled by setting `$ALLOW_HTTP_AUTH=false` in the frontend configuration file (zabbix.conf.php).
-    GSM modem for SMS notifications now can be specified in the new [SMSDevices](/manual/appendix/config/zabbix_server#smsdevices) parameter limiting the ability to misconfigure the GSM modem path from the frontend.

[comment]: # ({/5c791ae3-c315158e})

[comment]: # ({d855bd8c-e162a59a})
#### Configuration file validation

The possibility of configuration file validation has been added to the maintenance commands of
Zabbix [server](/manpages/zabbix_server), [proxy](/manpages/zabbix_proxy), [agent](/manpages/zabbix_agentd), [agent 2](/manpages/zabbix_agent2), and [web service](/manpages/zabbix_web_service).
The validation can be done using the *-T --test-config* option.
In case of successful validation, the exit code will be "0"; otherwise, the component will exit with non-zero exit code and a corresponding error message. Warnings (e.g., in case of a deprecated parameter) will not affect successful exit code.

[comment]: # ({/d855bd8c-e162a59a})

[comment]: # ({0f273a52-4f103de8})

#### Detecting cURL library features at runtime

Previously cURL library features were detected at build time of Zabbix server, proxy or agent. If cURL features were upgraded, to make use of them the respective Zabbix component had to be recompiled.

Now only a restart is required for upgraded cURL library features to become available in Zabbix. Recompilation is no longer required. This is true for Zabbix server, proxy or agent.

See also the [upgrade notes](/manual/installation/upgrade_notes_700).

[comment]: # ({/0f273a52-4f103de8})

[comment]: # ({7c98fa8e-f8efdf69})

#### Agent 2 configuration

**Buffer size**

The default value of the [BufferSize](/manual/appendix/config/zabbix_agent2) configuration parameter for Zabbix agent 2 has been increased from 100 to 1000.

**Empty values allowed**

Empty values are now allowed in plugin-related configuration parameters on Zabbix agent 2.

[comment]: # ({/7c98fa8e-f8efdf69})

[comment]: # ({f79a9256-8ddbbbf0})
#### Setting Windows agent service startup type

The option to set the startup type of the Zabbix [agent](/manual/concepts/agent#options)/[agent 2](/manual/concepts/agent2#options) Windows service (`-S --startup-type`) has been added.
This option allows configuring the agent/agent 2 service to start automatically at Windows startup (`automatic`), after the automatically started services have completed startup (`delayed`), when started manually by a user or application (`manual`) or to disable the service entirely (`disabled`).

When performing [Windows agent installation from MSI](/manual/installation/install_from_packages/win_msi), the default startup type on Windows Server 2008/Vista and later versions is now `delayed` if not specified otherwise in the `STARTUPTYPE` [command-line parameter](/manual/installation/install_from_packages/win_msi#installation-from-command-line).
This improves the reliability and performance of the Zabbix agent/agent 2 Windows service, particularly during system restarts.

[comment]: # ({/f79a9256-8ddbbbf0})

[comment]: # ({28541b2b-numeric})
#### Support for the old numeric type dropped

The old style of floating point values, previously deprecated, is no longer supported, as numeric values of extended range are used.

[comment]: # ({/28541b2b-numeric})

[comment]: # ({e277ac3f-75ed5382})

#### Vault prefix parameter added to configuration files

The configuration files *zabbix_server.conf* and *zabbix_proxy.conf* have been supplemented with a new, optional parameter `Vault Prefix`; *zabbix.conf.php* has been supplemented with the optional `$DB['VAULT_PREFIX']`, and *setup.php* has been updated accordingly.

The vault paths for [CyberArk](/manual/config/secrets/cyberark) and [HashiCorp](/manual/config/secrets/hashicorp) are therefore no longer hardcoded to allow for vault deployments with non-standard paths.

[comment]: # ({/e277ac3f-75ed5382})

[comment]: # ({6c09dfee-3a6f2dd4})
## Discovery

[comment]: # ({/6c09dfee-3a6f2dd4})

[comment]: # ({8fba0ae8-dc0a44cf})
#### Concurrency in network discovery

Previously each network discovery rule was processed by one discoverer process. Thus all service checks within the rule could only be performed 
sequentially. 

In the new version the network discovery process has been reworked to allow concurrency between service checks. 
A new discovery manager process has been added along with a configurable number of discovery workers (or threads). 

The discovery manager processes discovery rules and creates a discovery job per each rule with tasks (service checks). 
The service checks are picked up and performed by the discovery workers. Only those checks that have the same IP and port are 
scheduled sequentially because some devices may not allow concurrent connections on the same port. 

A new `zabbix[discovery_queue]` internal item allows to monitor the number of discovery checks in the queue.

The [StartDiscoverers](/manual/appendix/config/zabbix_server#startdiscoverers) parameter now determines the total number of 
available discovery workers for discovery. The default number of StartDiscoverers has been upped from 1 to 5, and the range from 0-250 to 0-1000. 
The `discoverer` processes from previous Zabbix versions have been dropped.

Additionally: 

-   All service checks are now performed [asynchronously](#asynchronous-pollers), except for LDAP checks;
-   The number of simultaneous asynchronous checks per each service check type (or the number of available workers for all synchronous service checks) is now configurable in the [frontend](/manual/discovery/network_discovery/rule) (see *Maximum concurrent checks per type*). This parameter is optional.
-   HTTP service check previously was the same as TCP check. Now HTTP/HTTPs checking is done via libcurl. If Zabbix server/proxy is compiled without libcurl, then HTTP checks will work like previously (i.e. as TCP checks), but HTTPS checks will not work.
-   Errors in the network discovery process will now be displayed in the frontend (in *Data collection* -> *Discovery*), for example:
    -   fping errors;
    -   incorrect SNMP OID;
    -   incorrect macro for item timeout;
    -   address range errors.

[comment]: # ({/8fba0ae8-dc0a44cf})

[comment]: # ({5df4b9fc-98dbfc99})
#### Adding host tags during discovery/autoregistration

Additional operations are now available for discovery and autoregistration events:

-   Add host tags
-   Remove host tags

[comment]: # ({/5df4b9fc-98dbfc99})

[comment]: # ({36d4ec0c-26e0b412})
#### Sharing discovered host groups

Low-level discovery rules can now link already discovered and existing host groups to hosts created by the same low-level discovery rules.
This affects host groups previously discovered and created by other low-level discovery rules based on the specified [group prototypes](/manual/discovery/low_level_discovery/host_prototypes#configuration).

[comment]: # ({/36d4ec0c-26e0b412})

[comment]: # ({81cf668d-3a73d90e})
## Connectors

The [data streaming](/manual/config/export/streaming) functionality is no longer experimental.

[comment]: # ({/81cf668d-3a73d90e})

[comment]: # ({d3a590e8-f06da8ef})
#### Stream selective data and configure attempt intervals

When streaming item values from Zabbix to external systems, you can now configure which item values the connector should stream based on their type of information (numeric (unsigned), numeric (float), character, etc.).

In addition, to avoid unsuccessful attempts to stream item values or events (for example, if the HTTP endpoint is busy or rate-limited), you can now also configure the attempt interval - how long the connector should wait after an unsuccessful attempt to stream data.

201, 202, 203, and 204 HTTP response codes are now also accepted by connectors as success (previously only 200).

[comment]: # ({/d3a590e8-f06da8ef})

[comment]: # ({9a0d249c-4ada1586})
#### Stream data to Apache Kafka

A new tool for [streaming](/manual/config/export/streaming) data to external systems - the [Kafka connector for Zabbix server](https://git.zabbix.com/projects/ZT/repos/kafka-connector/browse) - is now available.
The Kafka connector is a lightweight server written in Go, designed to forward item values and events from a Zabbix server to a Kafka broker.

[comment]: # ({/9a0d249c-4ada1586})

[comment]: # ({ebd4d44b-73abcb06})
## Templates

For new templates and changes to existing templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.0).

[comment]: # ({/ebd4d44b-73abcb06})

[comment]: # ({dcd54eb1-35832a7c})
## Frontend

[comment]: # ({/dcd54eb1-35832a7c})

[comment]: # ({367b3466-f646d297})
#### Multi-factor authentication

[Multi-factor authentication](/manual/web_interface/frontend_sections/users/authentication/mfa) (MFA) with Time-Based One-Time Password (TOTP) or Duo Universal Prompt authentication method can now be used to sign in to Zabbix, providing an additional layer of security beyond just a username and password.

[comment]: # ({/367b3466-f646d297})

[comment]: # ({da78c95b-3222f414})
#### US time format

Time and date displays in the frontend now conform to the US standard time/date display 
when the default (en_US) frontend language is used.

|Before|Now|
|-----|-----|
|![](../../../assets/en/manual/introduction/time_before.png)|![](../../../assets/en/manual/introduction/us_time_now.png)|

[comment]: # ({/da78c95b-3222f414})

[comment]: # ({4b95118e-7389886f})
#### Cloning simplified

Previously it was possible to *Clone* and *Full clone* [hosts](/manual/config/hosts/host#overview), [templates](/manual/config/templates/template#creating-a-template) 
and [maps](/manual/config/visualization/maps/map#creating-a-map).

Now the option *Clone* has been removed, and the option *Full clone* has been renamed to *Clone* while still preserving all of the previous functionality of *Full clone*.

[comment]: # ({/4b95118e-7389886f})

[comment]: # ({b23d45bf-e4dba1ee})
#### Icons replaced by fonts

All icons in the frontend have been switched from icon image sheets to fonts.

[comment]: # ({/b23d45bf-e4dba1ee})

[comment]: # ({9e673c0b-8a0c4fd0})
#### Modal forms

Several frontend forms are now opened in modal (pop-up) windows:

- [Network discovery rule](/manual/discovery/network_discovery/rule#rule-attributes) configuration;
- [Global script](/manual/web_interface/frontend_sections/alerts/scripts#configuring-a-global-script) configuration;
- [Event correlation](/manual/config/event_correlation/global#configuration) configuration;
- [Module](/manual/web_interface/frontend_sections/administration/general#modules)
configuration;
- [Media type](/manual/config/notifications/media) configuration;
- [Template](/manual/config/templates/template) configuration;
- [Trigger](/manual/config/triggers/trigger) and [trigger prototype](/manual/discovery/low_level_discovery/trigger_prototypes) configuration;
- [Item](/manual/config/items/item#configuration) and [item prototype](/manual/discovery/low_level_discovery/item_prototypes) configuration.

[comment]: # ({/9e673c0b-8a0c4fd0})

[comment]: # ({ec557ecb-8442e72a})
#### Collapsible advanced configuration

The *Advanced configuration* checkboxes, responsible for displaying advanced configuration options, have been replaced with collapsible blocks
(see, for example, [Connector configuration](/manual/config/export/streaming#configuration), [Service configuration](/manual/it_services/service_tree#service-configuration), [*Clock* widget configuration](/manual/web_interface/frontend_sections/dashboards/widgets/clock#configuration), etc.).
This improves user experience, as collapsing these blocks and saving the configuration will no longer reset the configured advanced options to their default values.

[comment]: # ({/ec557ecb-8442e72a})

[comment]: # ({eff1d36a-triggers100})
#### Improved menu section for top triggers

The menu section for viewing the top triggers is now named
[*Top 100 triggers*](/manual/web_interface/frontend_sections/reports/triggers_top).
The possibility to filter triggers by problem name and tags has been added.
Also, the number of detected problems instead of the number of status changes is now displayed for each trigger.

[comment]: # ({/eff1d36a-triggers100})

[comment]: # ({a79d4c37-1bc98669})
#### Increased character limit for configuration fields

**URL fields**

The character limit for all URL fields is now 2048 characters.
This now includes: *Tile URL* for settings related to [geographical maps](/manual/web_interface/frontend_sections/administration/general#geographical-maps),
*Frontend URL* for configuring miscellaneous [frontend parameters](/manual/web_interface/frontend_sections/administration/general#other-parameters),
*URLs* for [network maps](/manual/config/visualization/maps/map#creating-a-map) and [network map elements](/manual/config/visualization/maps/map#adding-elements),
*URL A-C* for [host inventory](/manual/api/reference/host/object#host-inventory) fields,
and *URL* for the [URL dashboard widget](/manual/web_interface/frontend_sections/dashboards/widgets/url#url).

**Authentication fields**

The character limit for authentication fields *User/User name* and *Password* is now 255 characters.
This applies to configuring HTTP authentication for [HTTP agent](/manual/config/items/itemtypes/http#configuration) items, [web scenarios](/manual/web_monitoring#configuring-authentication), and [connectors](/manual/config/export/streaming#configuration),
as well as configuring authentication for [simple checks](/manual/config/items/itemtypes/simple_checks/#overview),
[ODBC monitoring](/manual/config/items/itemtypes/odbc_checks#item-configuration-in-zabbix-frontend),
[SSH checks](/manual/config/items/itemtypes/ssh_checks#item-configuration),
[Telnet checks](/manual/config/items/itemtypes/telnet_checks),
and [JMX monitoring](/manual/config/items/itemtypes/jmx_monitoring#adding-jmx-agent-item).

[comment]: # ({/a79d4c37-1bc98669})

[comment]: # ({39ee6462-a1c35da8})
#### Item and preprocessing test result truncation

When [testing items](/manual/config/items/item#testing) or [testing preprocessing steps](/manual/config/items/preprocessing/testing), values retrieved from a host and test results are now truncated to a maximum size of 512KB when sent to the frontend.
Note that data larger than 512KB is still processed fully by Zabbix server.

[comment]: # ({/39ee6462-a1c35da8})

[comment]: # ({e37fa4fa-1abb55d0})
#### Host dashboards tabs

All of the configured [host dashboards](/manual/web_interface/frontend_sections/monitoring/hosts/dashboards) for the selected host are now displayed as tabs under the host dashboards page header, replacing the previous dropdown in the upper right corner.
This allows easy transition between various host dashboards and improves navigation through monitoring data.

[comment]: # ({/e37fa4fa-1abb55d0})

[comment]: # ({2a8835f4-142709be})
#### Audit log

In *Administration* → [*Audit log*](/manual/web_interface/frontend_sections/administration/audit_log), you can now enable/disable audit logging of low-level discovery, network discovery and autoregistration activities performed by the server (System user).

The default period of storing audit log records before those are deleted by the housekeeper has been changed from 365 days to 31 days.

[comment]: # ({/2a8835f4-142709be})

[comment]: # ({f4aa0673-8a727d0d})
#### Latest data filter

In *Monitoring* → [*Latest data*](/manual/web_interface/frontend_sections/monitoring/latest_data), the subfilter and data are no longer displayed by default if the filter is not set.

If upgrading from previous Zabbix versions, see also: [Upgrade notes for 7.0.0](/manual/installation/upgrade_notes_700#latest-data-filter).

[comment]: # ({/f4aa0673-8a727d0d})

[comment]: # ({38033b0f-1af58644})
#### Minimum required PHP version

The minimum required PHP version has been raised from 7.4.0 to 8.0.0.

[comment]: # ({/38033b0f-1af58644})

[comment]: # ({67bc28d5-0d3d3e8e})
#### Renamed elements

-   Some [dashboard widget](/manual/web_interface/frontend_sections/dashboards/widgets) parameters with the label *Tags* have been renamed for more clarity:
*Item tags* (for *Data overview* widget), *Scenario tags* (for *Web monitoring* widget);
*Problem tags* (for *Graph*, *Problem hosts*, *Problems*, *Problems by severity*, and *Trigger overview* widgets);
-   The action link to editing of the map contents, available from the map list in the *Monitoring* → [*Maps*](/manual/web_interface/frontend_sections/monitoring/maps) section, has been renamed from *Constructor* to *Edit*;
-   The fields for setting history and trend storage periods in the [item](/manual/config/items/item#configuration) and [item prototype](/manual/discovery/low_level_discovery/item_prototypes) configuration forms have been renamed;
-   In *Top hosts* widget [configuration](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts#configuration), the fields *Order column* and *Host count* have been renamed *Order by* and *Host limit* to better describe their functions.
-   In *Graph* widget configuration, the [legend](/manual/web_interface/frontend_sections/dashboards/widgets/graph#legend) field *Display min/max/avg* has been renamed to *Display min/avg/max*, and [data set](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set) fields *host pattern* and *item pattern* have been renamed to *host patterns* and *item patterns*.
-   In [User profile](/manual/web_interface/user_profile#user-profile) settings, the *Messaging* tab has been renamed to *Frontend notifications*, in which the *Frontend messaging* option has also been renamed to *Frontend notifications*.

[comment]: # ({/67bc28d5-0d3d3e8e})

[comment]: # ({ab826ed0-f355ddd7})
#### Miscellaneous

-   Icons of the main menu have been updated;
-   Messages indicating the absence of data or unset filters (in widgets or pop-up filters with no data to display) have been updated.
    Additionally, the "Displaying 0 of 0 found" footer has been removed in cases where there is no data to display or when filtering (or using [global search](/manual/web_interface/global_search#search-results)) results in no matches.
-   Zabbix frontend and Zabbix server **version numbers** are now viewable on the [System information page](/manual/web_interface/frontend_sections/reports/status_of_zabbix);
-   All actions where the media type is used are now displayed in the [media type](/manual/web_interface/frontend_sections/alerts/mediatypes) list (*Used in actions* column). Previously actions where the *Send only to* [option](/manual/config/notifications/action/operation#operation-details) in action operation configuration was "All" were not included in the media type *Used in actions* column;
-   New filtering option has been added to [Latest data](/manual/web_interface/frontend_sections/monitoring/latest_data) section: it now allows you to filter items by their state (supported/unsupported);
-   New *Acknowledgement status* filtering option has been added to [Problems](/manual/web_interface/frontend_sections/monitoring/problems) section: it now allows you to filter problems by their state (unacknowledged/acknowledged/acknowledged by me);
-   Standard window close button has been added to popup windows intended for configuring and mass updating of the map elements and shapes;
-   Configuration of [user group](/manual/config/users_and_usergroups/usergroup) permissions and tags for filtering viewable problems has been refined.
    Now it is possible to select several host/template groups at once for assigning the same permissions to those.
-   [Snoozing](/manual/web_interface/user_profile/global_notifications#global-messages-displayed) global notifications in one browser will now snooze them across all browsers/devices where the user is logged in.
-   The *Override host* parameter in the [*Item value*](/manual/web_interface/frontend_sections/dashboards/widgets/item_value#configuration) widget has been moved before the *Advanced configuration* section for better usability.

[comment]: # ({/ab826ed0-f355ddd7})

[comment]: # ({ddb0683d-fce9e0aa})
## Plugins

[comment]: # ({/ddb0683d-fce9e0aa})

[comment]: # ({5dcd021a-dcdddb11})
#### Ember+

A new plugin for direct monitoring of Ember+ by Zabbix agent 2 has been added.

For more information, see:

-   [Ember+ plugin readme](https://git.zabbix.com/projects/AP/repos/ember-plus/browse)
-   [Agent 2 items](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#ember.get)
-   [Ember+ plugin parameters](/manual/appendix/config/zabbix_agent2_plugins/ember_plus_plugin)
-   [Agent 2 installation](/manual/concepts/agent2#installation)

[comment]: # ({/5dcd021a-dcdddb11})

[comment]: # ({4701c597-group})
## Installation

[comment]: # ({/4701c597-group})

[comment]: # ({924abd92-note})
#### Separate installation packages for RHEL derivatives

Dedicated [installation packages](/manual/installation/install_from_packages/rhel) are available
for versions 8 and 9 of AlmaLinux, CentOS Stream, Oracle Linux, and Rocky Linux. Earlier,
single installation packages were provided for RHEL and RHEL-based distributions.
Now separate packages are used for RHEL and each of its above-mentioned derivatives
to avoid potential problems with binary incompatibility.

[comment]: # ({/924abd92-note})

[comment]: # ({4d03d915-5ce89804})
#### Support for ARM64/AArch64

ARM64/AArch64 installation packages are now available for Debian, RHEL 8, 9 and its derivatives, as well as SLES/OpenSUSE Leap 15.

[comment]: # ({/4d03d915-5ce89804})
