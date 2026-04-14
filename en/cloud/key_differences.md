[comment]: # aside:4

[comment]: # ({4586a3ab-1878ebdb})
# Key differences of Zabbix Cloud

[comment]: # ({/4586a3ab-1878ebdb})

[comment]: # ({3863d4e9-78206528})
## Introduction

[Zabbix Cloud](https://zabbix.com/cloud) is a cloud-based platform allowing its users to run self-contained Zabbix instances in the cloud (cloud nodes).

Compared to a regular, on-premise Zabbix deployment:

-   No installation or maintenance is required.
-   Cloud nodes are fully managed by Zabbix.
-   Cloud nodes can be started within minutes.

This service is offered on a pay-as-you-go basis (a **free trial** is available).

[comment]: # ({/3863d4e9-78206528})

[comment]: # ({d1532222-9c880c53})
#### Comparison table

While most of the functionality overlaps between on-premise Zabbix installations and cloud nodes, there are also differences.
A summary comparison table is provided below. 
Subsequent sections describe selected items in detail.

|Feature / Aspect|Zabbix Cloud|Zabbix on‑premises|
|--|----|----|
|*Release cycle*|In step with LTS [releases](https://www.zabbix.com/life_cycle_and_release_policy)|You choose your Zabbix version (stable, beta, custom builds)|
|*Ease of use*|Ready-to-use platform, fully managed by Zabbix|Requires [installation](/manual/installation), configuration and maintenance|
|*Vulnerability patching*|Automatic OS/Zabbix patching|Manual patching by user|
|*HTTPS certificate*|Valid certificate out‑of‑the‑box (no Let's Encrypt)|Self‑signed by default (Let's Encrypt or other CA can be configured)|
|*DB performance*<br>(INSERT/UPDATE/SELECT)|Auto‑partitioning for max speed; no long-running DELETEs|Manual partitioning & cleanup (long DELETE transactions possible)|
|*Performance tuning*|Pre‑tuned by Zabbix Cloud team (no changelogs)|Full visibility & control over tuning parameters|
|*Firewall control*|Managed by Zabbix Cloud team; GUI/trapper ports not exposed publicly|Full control of firewall rules and port exposure|
|*DB isolation & protection*|Highly isolated, no direct DB/SSH access|Depends on your network and host [security](/manual/best_practices/security)|
|*High availability (HA)*|Runs on a highly-available cloud platform,<br>Zabbix proxies can be used for higher data-collection resilience|User-managed HA|
|*[SNMP traps](#snmp-traps)*|Only via dedicated proxy (no HA/load‑balanced trap receiver)|Direct or via proxy, HA/load‑balance possible|
|*[SNMP polling](#snmp-polling)*|Hard without proxies (each device needs NAT/custom port)|Native [SNMP polling](/manual/config/items/itemtypes/snmp); proxy optional|
|*[Retention settings](#retention-settings)*|[History/Trends/Audit](/cloud/node_configuration#history-tab) only via UI (no API or configuration file)|Configurable in Zabbix [server configuration file](/manual/appendix/config/zabbix_server) or via [API](/manual/api/reference#monitoring)|
|*[Custom scripts](#custom-scripts)*|[`AlertScriptsPath`](/manual/appendix/config/zabbix_server#alertscriptspath), [`ExternalScripts`](/manual/appendix/config/zabbix_server#externalscripts), frontend & community modules not supported|Fully supported ([scripts](/manual/config/notifications/media/script) path, [modules](/manual/extensions/frontendmodules), integrations)|
|*[ODBC monitoring](#odbc-monitoring)*|Only PostgreSQL (driver `{postgresql}`); MariaDB plugin present as a placeholder|ODBC for PostgreSQL, MySQL, Oracle, etc. - fully configurable|
|*Limiting ODBC calls*|Not possible ([`StartODBCPollers=1`]((/manual/appendix/config/zabbix_server#startodbcpollers)) only; heavy sync queries block other work)|Fully tunable poller count & scheduling|
|*[SAML certificate upload](#saml-certificate-upload)*|Not supported|Supported via UI or API|
|*[Scheduled reports](#scheduled-reports)*|Must [create](/manual/config/notifications/media#configuring-media-type) own Email media (script media unsupported)|Supports both script and Email media out‑of‑the‑box|
|*[Host interface for active checks](#active-checks-interface)*|Platform-issued IP address (created automatically)|Interfaces managed by you; IPs under your control|

[comment]: # ({/d1532222-9c880c53})

[comment]: # ({d0e4c321-differences})
#### Feature differences

[comment]: # ({/d0e4c321-differences})

[comment]: # ({7fbeee69-traps})
##### SNMP traps

[SNMP traps](/manual/config/items/itemtypes/snmptrap) are only supported through a dedicated Zabbix proxy.
If SNMP trap monitoring is required, automated load balancing or high availability for the proxy cannot be used because SNMP traps must be sent to a single IP address.

[comment]: # ({/7fbeee69-traps})

[comment]: # ({582d9d24-polling})
##### SNMP polling  
Without proxies, SNMP polling requires each device to be exposed via NAT and custom ports.

[comment]: # ({/582d9d24-polling})

[comment]: # ({33c2f559-settings})
##### Retention settings

[History, trend, and audit log](/cloud/node_configuration#history-tab) retention periods can be configured only via the web interface in the cloud.
These settings cannot be configured through `zabbix_server.conf` or the API.

Manual per-item history overrides are not supported (partitioning is controlled globally).
Cloud node URLs do not accept the same query parameters as an on-premise installations.

[comment]: # ({/33c2f559-settings})

[comment]: # ({b7ea17c1-scripts})
##### Custom scripts

The following custom script types are not supported by Zabbix Cloud:

-   Alert scripts (`AlertScriptsPath`)
-   External scripts (`ExternalScripts`)
-   Frontend scripts on Zabbix Server

Community-developed frontend modules cannot be installed.

[comment]: # ({/b7ea17c1-scripts})

[comment]: # ({1b9f04a1-monitoring})
##### ODBC monitoring

Zabbix Cloud supports [ODBC monitoring](/manual/config/items/itemtypes/odbc_checks) only for PostgreSQL.
Use the official Zabbix [ODBC template](/manual/config/templates_out_of_the_box/odbc_checks) and define the connection string in the template using:

```yaml
Driver={postgresql}
```

A MariaDB plugin is also installed but currently not functional.
If used, define:

```yaml
Driver={mysql}
```

::: noteimportant
There is no known working configuration for Oracle MySQL 8.0 in Zabbix Cloud.
While simple queries (such as `SELECT 1`) may succeed, more complex queries return `SQL_ERROR`.<br><br>
It is not possible to limit ODBC calls (`StartODBCPollers=1` only).
Heavy synchronous reporting may impact performance, and only a single `SELECT` can run at a time.
:::

[comment]: # ({/1b9f04a1-monitoring})

[comment]: # ({ad8acde6-access})
##### Infrastructure access

Zabbix Cloud does not provide SSH access to the underlying nodes, nor does it permit direct database connections (for example, to port 3306).
All configuration, monitoring, and troubleshooting activities must be carried out via the cloud UI or API, ensuring that the OS and database layers remain isolated and secured.

[comment]: # ({/ad8acde6-access})

[comment]: # ({60d79322-checks})
##### Active check interface 

[Active checks](/manual/appendix/items/activepassive#active-checks) in the cloud automatically create a host interface with an IP unrelated to your on-premise network.
By default, this IP may be external.
To maintain consistency, you can manually delete or adjust the host interface after creation.

[comment]: # ({/60d79322-checks})

[comment]: # ({5e82700f-upload})
##### SAML certificate upload

[SAML authentication](/manual/web_interface/frontend_sections/users/authentication/saml) is not supported because few providers accept unencrypted or unsigned SAML messages.

[comment]: # ({/5e82700f-upload})

[comment]: # ({1cd577ac-reports})
##### Scheduled reports

The default *Cloud Email* media type uses a script transport and cannot be used for [scheduled reports](/manual/web_interface/frontend_sections/reports/scheduled).
To send reports by email:

1. Create a new Email media type.
2. Assign the email media to your user in *User settings > Media*.
3. Select that media type when configuring scheduled reports.

[comment]: # ({/1cd577ac-reports})
