[comment]: # ({b2e1bf8f-e03ef403})
# 25 What's new in Zabbix 7.0.20

**Warning!** Upgrading to this version is not recommended due to [errors](/manual/installation/known_issues#known-issues-in-7.0.20) related to graphs and the Zabbix agent 2 MySQL plugin.

[comment]: # ({/b2e1bf8f-e03ef403})

[comment]: # ({1c097f95-8b3f0169})
#### PostgreSQL 18 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for PostgreSQL is now 18.X.

[comment]: # ({/1c097f95-8b3f0169})

[comment]: # ({44b7ec6c-55b7badf})
#### TimescaleDB 2.22 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.22.X.

[comment]: # ({/44b7ec6c-55b7badf})

[comment]: # ({0f968cb0-0479c005})
#### Redis plugin — TLS support and startup-time validation

TLS support has been added to the [Redis plugin](/manual/appendix/config/zabbix_agent2_plugins/redis_plugin) for Zabbix agent 2.

Startup-time validation of the plugin TLS configuration was implemented and validation/error messages improved.
An invalid configuration logic (for example: using connection type `verify_full` without specifying `TLSCAFile`) can prevent Zabbix agent 2 from starting.

[comment]: # ({/0f968cb0-0479c005})

[comment]: # ({962c6f2b-9afd74cd})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.20).

[comment]: # ({/962c6f2b-9afd74cd})
