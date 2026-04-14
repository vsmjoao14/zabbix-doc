[comment]: # ({06a651a7-ab6df1ee})
# 33 Upgrade notes for 7.0.22

[comment]: # ({/06a651a7-ab6df1ee})

[comment]: # ({b7a15027-684ec05b})

## Breaking changes

[comment]: # ({/b7a15027-684ec05b})

[comment]: # ({b4a39b4d-f9b2cce3})
#### Restricted permissions for log files

Zabbix component log files are now created with read-write permissions for the file owner only.
Additionally the files are readable by the owner group.
All other permissions are denied.

On Linux, this change is from 0666 to 0640 permissions.
The change affects Zabbix server, proxy and agent log files.
Permissions for Zabbix agent 2 log files were updated from 0644 to 0640 (by removing read permission for others).

In addition, several **other files** are now created with 0640 permissions:

-   UNIX pid files for Zabbix processes
-   [data export](/manual/appendix/install/real_time_export) files
-   [temporary files](/manual/config/items/itemtypes/simple_checks) for `icmpping*` checks
-   [log persistent](/manual/config/items/itemtypes/log_items#notes-on-persistent-files-for-log-items) files

[comment]: # ({/b4a39b4d-f9b2cce3})

[comment]: # ({d336b73c-d9c132ec})
## Other

[comment]: # ({/d336b73c-d9c132ec})

[comment]: # ({371476da-e0a0f8af})
#### MySQL replication status queries handled by Zabbix agent 2

Zabbix agent 2 [MySQL plugin](/manual/appendix/config/zabbix_agent2_plugins/mysql_plugin) now supports both `SHOW SLAVE STATUS` and `SHOW REPLICA STATUS`.
The plugin automatically selects and executes the appropriate statement depending on the server version and returns the result in the usual JSON format.

Agent 2 items such as [`mysql.replication.discovery`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#mysql.replication.discovery) and [`mysql.replication.get_slave_status`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#mysql.replication.get.slave.status) work with servers that use either `SHOW SLAVE STATUS` or `SHOW REPLICA STATUS`.
No changes to existing agent 2 items or agent 2 templates are required.

[comment]: # ({/371476da-e0a0f8af})

[comment]: # ({b1dfb931-810428c6})
#### Minimum supported Go version

The minimum supported Go version has been raised from 1.23 to 1.24.10.

If you previously built Zabbix [agent 2](/manual/concepts/agent2), agent 2 [loadable plugins](/manual/extensions/plugins#loadable-plugins), or [web service](/manual/concepts/web_service) from source using a Go version older than 1.24.10, it is recommended to rebuild these components using a [supported Go version](/manual/installation/requirements#agent-2) to receive the latest security updates and bug fixes.
Components built with an older Go version will continue to work, but [upgrading](/manual/installation/upgrade/sources#agent-upgrade-process) them will require a newer Go environment.

[comment]: # ({/b1dfb931-810428c6})

[comment]: # ({103de41e-fe999d7e})
#### Include files or folders in web service configuration

The [Include](/manual/appendix/config/zabbix_web_service#include) parameter has been added to the Zabbix web service configuration file. This parameter allows you to include individual files or all files in a directory in the configuration.

[comment]: # ({/103de41e-fe999d7e})
