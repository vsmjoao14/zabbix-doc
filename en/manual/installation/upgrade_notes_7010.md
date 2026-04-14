[comment]: # ({7b8071e2-d617909d})
# 21 Upgrade notes for 7.0.10

[comment]: # ({/7b8071e2-d617909d})

[comment]: # ({b7a15027-7956e0fa})

## Breaking changes

[comment]: # ({/b7a15027-7956e0fa})

[comment]: # ({ff3388e2-015fd01e})

#### MSSQL Zabbix agent 2 plugin update

The template [MSSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) has been updated with filters to include or exclude discovered quorum members by name as well as a service filter that allows filtering by cluster name to exclude empty clusters. To have the template work without errors, the [MSSQL Zabbix agent 2 plugin](/manual/appendix/config/zabbix_agent2_plugins/mssql_plugin) must be updated to a version equal to or above 7.0.10.

[comment]: # ({/ff3388e2-015fd01e})

[comment]: # ({d336b73c-d9c132ec})
## Other

[comment]: # ({/d336b73c-d9c132ec})

[comment]: # ({44194c3e-ea4717af})
#### Improved DNS resolution handling for agent pollers

In this version, the agent poller will attempt to connect to all addresses returned by the DNS lookup. This improvement ensures that if one IP address is unreachable, the agent poller can try the next one, increasing the likelihood of a successful connection.

[comment]: # ({/44194c3e-ea4717af})
