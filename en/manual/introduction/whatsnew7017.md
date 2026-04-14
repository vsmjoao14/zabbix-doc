[comment]: # ({69d2274b-26ee4daf})
# 22 What's new in Zabbix 7.0.17

[comment]: # ({/69d2274b-26ee4daf})

[comment]: # ({32008273-8b3f0169})
#### TimescaleDB 2.20 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.20.X.

[comment]: # ({/32008273-8b3f0169})

[comment]: # ({87113c8e-1090ba37})
#### Server/proxy preprocessing diagnostic information

Preprocessing diagnostics have been improved by highlighting top item IDs with the longest processing times. This information is accessible by running Zabbix server or proxy with the diaginfo runtime option, for example `zabbix_server -R diaginfo=preprocessing`.

[comment]: # ({/87113c8e-1090ba37})

[comment]: # ({315cf30a-ab5d60b2})
#### Bypass preprocessing manager for items without preprocessing

To reduce processing load, item values from items that have neither preprocessing nor dependent items are added directly to the history cache or sent to the LLD manager (see [Preprocessing details](/manual/config/items/preprocessing/preprocessing_details)).
Previously, all item values passed through the preprocessing manager regardless of preprocessing configuration.

[comment]: # ({/315cf30a-ab5d60b2})

[comment]: # ({e063190c-55b7badf})
#### GLPI webhook integration updated

The [GLPI media type](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0) now supports authentication using application tokens.

[comment]: # ({/e063190c-55b7badf})

[comment]: # ({5a50f806-725f833a})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.17).

[comment]: # ({/5a50f806-725f833a})
