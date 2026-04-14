[comment]: # ({31822348-497c3c0f})
# 15 What's new in Zabbix 7.0.10

See [breaking changes](/manual/installation/upgrade_notes_7010#breaking_changes) for this version.

[comment]: # ({/31822348-497c3c0f})

[comment]: # ({bc7b3e24-ea823e9d})
#### PHP support

The maximum supported version for PHP is now 8.4.

[comment]: # ({/bc7b3e24-ea823e9d})

[comment]: # ({14ad1f32-0f30a79c})
#### TimescaleDB 2.18 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.18.X.

[comment]: # ({/14ad1f32-0f30a79c})

[comment]: # ({611352ab-9d1fc101})
#### Host availability status calculation

The [availability](/manual/web_interface/frontend_sections/data_collection/hosts) status of all host interfaces of a single type (Agent, SNMP, IPMI, JMX) is now determined only by those interfaces that are used by at least one enabled item.
It is no longer determined by all interfaces of the same type, regardless of whether any items use them.

[comment]: # ({/611352ab-9d1fc101})

[comment]: # ({ca1237a8-badc718d})

#### Information column in action list

An *Info* column has been added to the [action list](/manual/web_interface/frontend_sections/alerts/actions). If everything is working correctly, nothing is displayed in this column. In case of errors, such as missing action operations or conditions after upgrade/low-level discovery, a warning icon is displayed. You can hover over the icon to see a tooltip with the error description.

Additionally, actions are no longer being disabled:

-    if a user deletes objects used in action conditions or operations;
-    if objects used in action conditions or operations are no longer discovered by low-level discovery and have been removed (after the *Delete lost resources* period).

Now, when attempting to delete objects that are used in action conditions or operations, the user will receive a corresponding error message. Previously, objects were simply deleted without any warning and the action was disabled, which was not entirely transparent.

[comment]: # ({/ca1237a8-badc718d})

[comment]: # ({6275a3b4-77b8faf5})
#### User parameter added to Redis Zabbix agent 2 plugin

In the [Redis Zabbix agent 2 plugin](/manual/appendix/config/zabbix_agent2_plugins/redis_plugin) configuration file, the `User` parameter now allows specifying a username for authenticating with Redis servers that use Access Control Lists (ACLs), which provides an alternative to using a global administrator password.

[comment]: # ({/6275a3b4-77b8faf5})

[comment]: # ({cfdd81d0-c9188a48})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.10).

[comment]: # ({/cfdd81d0-c9188a48})
