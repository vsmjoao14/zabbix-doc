[comment]: # ({29d23bec-e03ef403})
# 18 What's new in Zabbix 7.0.13

[comment]: # ({/29d23bec-e03ef403})

[comment]: # ({663db89e-8b3f0169})
#### TimescaleDB 2.19 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.19.X.

[comment]: # ({/663db89e-8b3f0169})

[comment]: # ({eb9bc612-f7a478e4})
#### PostgreSQL plugin for Zabbix agent 2 updated

The [PostgreSQL Zabbix agent 2 plugin](https://git.zabbix.com/projects/AP/repos/postgresql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) has been updated for compatibility with PostgreSQL 17 and now uses the new `pg_stat_checkpointer` system view for checkpoint statistics (previously `pg_stat_bgwriter`).

[comment]: # ({/eb9bc612-f7a478e4})

[comment]: # ({d105f2ce-4c0a600f})
#### VMware datastore discovery

The item [vmware.datastore.discovery[]](/manual/vm_monitoring/vmware_keys#vmware.datastore.discovery) now supports filtering by hypervisor or virtual machine unique ID. 

[comment]: # ({/d105f2ce-4c0a600f})

[comment]: # ({e351bcdd-f1a2331e})
#### Secret macro resolution

[Secret user macro](/manual/config/macros/secret_macros) values will now remain masked in [locations](/manual/config/macros/secret_macros#unmasked-locations) that support secret macro resolution if they are referenced indirectly.
For example, {ITEM.KEY}, {ITEM.KEY<1-9>}, {LLDRULE.KEY} built-in macros used in media types (Script or Webhook parameters) will resolve to item keys containing masked secret macros, such as `net.tcp.port[******,******]` instead of `net.tcp.port[192.0.2.0,80]`.

[comment]: # ({/e351bcdd-f1a2331e})

[comment]: # ({bce4afbf-2f79ea93})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.13).

[comment]: # ({/bce4afbf-2f79ea93})
