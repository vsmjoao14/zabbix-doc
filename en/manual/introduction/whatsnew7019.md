[comment]: # ({5a504397-f6310e68})
# 24 What's new in Zabbix 7.0.19

[comment]: # ({/5a504397-f6310e68})

[comment]: # ({f6a3fb8d-49ed7bc4})
#### TNS name support for Oracle plugin

Oracle-native TNS name support has been added to the Oracle plugin in Zabbix agent 2. The TNS key or TNS value can be specified on the level of item key [parameters](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracleping) or the plugin [configuration](/manual/appendix/config/zabbix_agent2_plugins/oracle_plugin) (for named session or default parameters).

TNS name support allows connection description in a clustered DB environment with a single Zabbix host. For more information, see the Oracle plugin [readme](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/oracle/README.md?at=release%2F7.0).

[comment]: # ({/f6a3fb8d-49ed7bc4})

[comment]: # ({666c40e9-9f2be1e9})
#### Increased maximum timeout for the zabbix_get and zabbix_js

The maximum value for the `timeout` parameter of the [zabbix_get](/manual/concepts/get) and [zabbix_js](/manual/concepts/js) command-line utilities has been increased to 600 seconds.

[comment]: # ({/666c40e9-9f2be1e9})

[comment]: # ({8f132ed9-55b7badf})
#### MariaDB 12.0 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for MariaDB is now 12.0.X.

[comment]: # ({/8f132ed9-55b7badf})

[comment]: # ({dafe171d-6218ee18})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.19).

[comment]: # ({/dafe171d-6218ee18})

[comment]: # ({58e38331-1610517e})
#### Highlight whole row in Problems view and Problems widget

The *Highlight whole row* option is now available in the non-compact [Monitoring > Problems](/manual/web_interface/frontend_sections/monitoring/problems#overview) view and in the [Problems](/manual/web_interface/frontend_sections/dashboards/widgets/problems) dashboard widget.

[comment]: # ({/58e38331-1610517e})
