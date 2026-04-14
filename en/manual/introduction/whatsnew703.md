[comment]: # ({bdf7d8a8-ebe04d16})
# 8 What's new in Zabbix 7.0.3

See [breaking changes](/manual/installation/upgrade_notes_703#breaking_changes) for this version.

[comment]: # ({/bdf7d8a8-ebe04d16})

[comment]: # ({df7a2c84-b336e0e4})
## Items

[comment]: # ({/df7a2c84-b336e0e4})

[comment]: # ({a4756ffe-b36a6bdf})
#### Proxy group discovery

A **zabbix[proxy group,discovery]** [internal item](/manual/config/items/itemtypes/internal#proxy.group.e) has been added returning a list of proxy groups with configuration data and real-time data.

[comment]: # ({/a4756ffe-b36a6bdf})

[comment]: # ({71ce006b-830bbc97})
#### Special characters supported in ODBC check user password

Special characters are now supported when specifying the [ODBC check](/manual/config/items/itemtypes/odbc_checks#item-configuration-in-zabbix-frontend) user password in the frontend.

[comment]: # ({/71ce006b-830bbc97})
