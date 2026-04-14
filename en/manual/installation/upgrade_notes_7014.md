[comment]: # ({c16c2484-44101fd6})
# 25 Upgrade notes for 7.0.14

[comment]: # ({/c16c2484-44101fd6})

[comment]: # ({2eff42de-0572a51a})
::: notewarning
In this version, the Zabbix [preprocessing](/manual/config/items/preprocessing) manager may cause high CPU utilization when multiple values are received for a single item at once (such as during log monitoring) and more than one preprocessing worker is configured.
As a temporary workaround, set the `StartPreprocessors` [server](/manual/appendix/config/zabbix_server#startpreprocessors)/[proxy](/manual/appendix/config/zabbix_proxy#startpreprocessors) configuration parameter to `1`.
The issue has been fixed in Zabbix 7.0.15.<br><br>
We recommend upgrading to Zabbix 7.0.15 as soon as possible.
:::

[comment]: # ({/2eff42de-0572a51a})

[comment]: # ({d356ad7d-f5a3f2f9})
#### SNMP walk and get retries increased

[SNMP agent](/manual/config/items/itemtypes/snmp) `walk` and `get` items now make up to 5 retries (instead of 1) to retrieve all values if previous attempts time out or fail.
Each retry resets the timeout and resumes from the last successful request, improving data reliability in case of packet loss or delayed responses during SNMP data collection.

Consider setting a low timeout in the [item configuration](/manual/config/items/item#configuration) form to avoid long delays if the device is unreachable (e.g., 3-second timeout can result in 15-second wait time).

[comment]: # ({/d356ad7d-f5a3f2f9})

[comment]: # ({6b2e934c-67cb4917})
#### Minimum supported Go version

The minimum supported Go version has been raised from 1.21 to 1.23.

If you previously built Zabbix [agent 2](/manual/concepts/agent2), agent 2 [loadable plugins](/manual/extensions/plugins#loadable-plugins), or [web service](/manual/concepts/web_service) from source using a Go version older than 1.23, it is recommended to rebuild these components using a [supported Go version](/manual/installation/requirements#agent-2) to receive the latest security updates and bug fixes.
Components built with an older Go version will continue to work, but [upgrading](/manual/installation/upgrade/sources#agent-upgrade-process) them will require a newer Go environment.

[comment]: # ({/6b2e934c-67cb4917})

[comment]: # ({3d7f2be9-fdf1e4ea})
#### Database connection parameters

[DBPort](/manual/appendix/config/zabbix_server#dbport) and [DBSocket](/manual/appendix/config/zabbix_server#dbsocket) are now mutually exclusive. When specifying database connection parameters, you may define either DBPort or DBSocket, or leave both undefined to use defaults.

[comment]: # ({/3d7f2be9-fdf1e4ea})
