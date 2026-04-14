[comment]: # ({30ccb8b9-5ec0c7f0})
# 6 What's new in Zabbix 7.0.1

See [breaking changes](/manual/installation/upgrade_notes_701#breaking_changes) for this version.

[comment]: # ({/30ccb8b9-5ec0c7f0})

[comment]: # ({df7a2c84-b189cf87})
## Items

[comment]: # ({/df7a2c84-b189cf87})

[comment]: # ({b3b524a7-4aa20d72})
#### VMware event log monitoring

The [vmware.eventlog](/manual/vm_monitoring/vmware_keys#vmware.eventlog) item now also returns user information.

[comment]: # ({/b3b524a7-4aa20d72})

[comment]: # ({2723d030-eb3b2d28})
#### DNS service performance

The [net.dns.perf](/manual/config/items/itemtypes/zabbix_agent/#net.dns.perf) item now returns a response time instead of `0` when the DNS server responds with an error code (for example, `NXDOMAIN` or `SERVFAIL`).

[comment]: # ({/2723d030-eb3b2d28})

[comment]: # ({aba3e3da-398808fd})
#### More secure JavaScript preprocessing

The JavaScript function [atob](/manual/config/items/preprocessing/javascript/javascript_objects#global-javscript-functions) now returns an array of 8-bit unsigned integers instead of a decoded string.

[comment]: # ({/aba3e3da-398808fd})

[comment]: # ({dcd54eb1-a6fc8de0})
## Frontend

[comment]: # ({/dcd54eb1-a6fc8de0})

[comment]: # ({17c54d47-21772542})
#### Pie chart visual options

With the [*Pie chart*](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart#displaying-options) widget set to display a doughnut chart, you can now configure the *Stroke width* parameter - the width of the chart sector border.

Additionally, when hovering over a sector, it now enlarges outward for a smoother visual effect, replacing the previous pop-out behavior.

[comment]: # ({/17c54d47-21772542})

[comment]: # ({af115c3b-70fb0ad8})
#### Pie chart and Graph data source options

The "Item list" type data sets for [*Graph*](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set) and [*Pie chart*](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart#data-set) widgets now support selecting compatible widgets as the [data source](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) for items.

[comment]: # ({/af115c3b-70fb0ad8})

[comment]: # ({c5aa0846-27c969c8})
## Templates

[comment]: # ({/c5aa0846-27c969c8})

[comment]: # ({18582fd5-7566f5b7})

For new templates and changes to existing templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.1).

[comment]: # ({/18582fd5-7566f5b7})

[comment]: # ({58cdb1db-77b04b84})
## Databases

[comment]: # ({/58cdb1db-77b04b84})

[comment]: # ({dd226cf7-ee4d11aa})
#### MySQL 8.4 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for MySQL is now 8.4.X.

[comment]: # ({/dd226cf7-ee4d11aa})

[comment]: # ({2a1871a4-12e5bf66})
#### MariaDB 11.4 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for MariaDB is now 11.4.X.

[comment]: # ({/2a1871a4-12e5bf66})

[comment]: # ({a5b8f0a9-1883ad86})
#### TimescaleDB 2.15 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.15.X.

[comment]: # ({/a5b8f0a9-1883ad86})
