[comment]: # ({39b75ea0-bc1eac2c})
# 11 What's new in Zabbix 7.0.6

[comment]: # ({/39b75ea0-bc1eac2c})

[comment]: # ({4d9e19a7-6c62872e})
#### TimescaleDB 2.17 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.17.X.

[comment]: # ({/4d9e19a7-6c62872e})

[comment]: # ({f616f683-7a505ed8})
#### PostgreSQL 17 support

PostgreSQL 17 is now [supported](/manual/installation/requirements#third-party-external-surrounding-software).

[comment]: # ({/f616f683-7a505ed8})

[comment]: # ({264acb8b-b1b16eb8})
#### Asynchronous poller state calculation

Asynchronous pollers are now considered busy if they have reached the limit set by the MaxConcurrentChecksPerPoller [server](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller)/[proxy](/manual/appendix/config/zabbix_proxy#maxconcurrentchecksperpoller) configuration parameter.
Utilization of poller processes can be monitored with the [zabbix[process,,,]](/manual/config/items/itemtypes/internal#process) internal item.

[comment]: # ({/264acb8b-b1b16eb8})

[comment]: # ({180d33f2-89ab50a2})
#### StartPreprocessors default increased

The default value of the StartPreprocessors [server](/manual/appendix/config/zabbix_server#startpreprocessors)/[proxy](/manual/appendix/config/zabbix_proxy#startpreprocessors) configuration parameter has been increased from 3 to 16.
To make the best use of available resources, the number of pre-started instances of preprocessing worker threads should be set to at least match the number of available CPU cores.
If preprocessing tasks are not CPU-bound and involve frequent network requests, configuring additional workers is recommended.

[comment]: # ({/180d33f2-89ab50a2})

[comment]: # ({65b427a7-ecdd4929})

#### MSSQL instance names supported in agent 2 plugin

It is now possible to specify MSSQL instance names as part of the connection string in MSSQL agent 2 plugin items, for example:

    mssql.custom.query[sqlserver://localhost/InstanceName,...]

Note that in this case **no port** must be specified. If port is specified, then the instance name will be ignored and the specified port will be used for connection.

[comment]: # ({/65b427a7-ecdd4929})

[comment]: # ({56523e48-c9a02fb6})
#### Performance counter query updated in MSSQL agent 2 plugin

The [performance counter query](https://git.zabbix.com/projects/AP/repos/mssql/browse/plugin/queries/perfcounter.get.sql?at=refs%2Fheads%2Frelease%2F7.0) of the MSSQL agent 2 plugin has been updated, resolving issues in the data retrieval of unnamed (default) MSSQL instances.

[comment]: # ({/56523e48-c9a02fb6})

[comment]: # ({ec3472b6-e8632ce8})

#### Maximum number of rows in widgets

The maximum number of rows that can be displayed has been increased from 100 to **1000** in several dashboard widgets:

-   Action log
-   Item history
-   Problems
-   Top hosts
-   Top triggers

1000 is now the value of ZBX_MAX_WIDGET_LINES parameter in frontend [definitions](/manual/web_interface/definitions).

[comment]: # ({/ec3472b6-e8632ce8})

[comment]: # ({8a26b8a4-91f9941d})
#### Templates

For new templates and changes to existing templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.6).

[comment]: # ({/8a26b8a4-91f9941d})
