[comment]: # ({1c59dd4d-f6310e68})
# 23 What's new in Zabbix 7.0.18

[comment]: # ({/1c59dd4d-f6310e68})

[comment]: # ({a4f69523-9f2be1e9})
#### TimescaleDB 2.21 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.21.X.

[comment]: # ({/a4f69523-9f2be1e9})

[comment]: # ({910ed579-snmp})
#### Automatic reload of SNMPv3 credentials

SNMP agent walk[] and get[] item checks now automatically reload updated SNMPv3 authentication and privacy settings when the corresponding SNMPv3 interface is modified.
The manual cache reload command [-R snmp_cache_reload](/manual/concepts/server#runtime-control) remains available for troubleshooting and for devices that do not fully comply with SNMPv3 specifications.

[comment]: # ({/910ed579-snmp})

[comment]: # ({64fb046f-b3a77c02})
#### Additional role support for Oracle plugin

Oracle plugin [items](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.diskgroups.stats) for Zabbix agent 2 now support additional roles such as SysBACKUP, SysDG, SysKM, or SysRAC in the login options.

[comment]: # ({/64fb046f-b3a77c02})

[comment]: # ({0b348be5-parameter})
#### smart.disk.discovery — new **type** parameter

The [smart.disk.discovery](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#smart.disk.discovery) item (Zabbix agent 2 S.M.A.R.T. plugin) now accepts an optional **type** parameter to specify a value to scan for the disks.

[comment]: # ({/0b348be5-parameter})
