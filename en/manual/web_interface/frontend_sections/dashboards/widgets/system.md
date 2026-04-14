[comment]: # ({29611942-c8e59db6})
# 25 System information

[comment]: # ({/29611942-c8e59db6})

[comment]: # ({b25faeae-b25faeae})
#### Overview

This widget displays the same information as in *Reports* → *[System
information](/manual/web_interface/frontend_sections/reports/status_of_zabbix)*,
however, a single dashboard widget can only display either the system stats or
the high availability nodes at a time (not both).

[comment]: # ({/b25faeae-b25faeae})

[comment]: # ({6b4b49a5-27793c11})
#### Configuration

To configure, select *System information* as type:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/system_information.png)

In addition to the parameters that are [common](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
for all widgets, you may set the following specific options:

|   |   |
|--|--------|
|*Show*|Select what to display:<br>**System stats** - display a summary of key Zabbix server and system data;<br>**High availability nodes** - display the status of high availability nodes (if [high availability cluster](/manual/concepts/server/ha) is enabled).|
|*Show software update check details*|Mark the checkbox to display Zabbix software update check details.<br>This option is only available if software update check is enabled in Zabbix server [configuration](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) and "System stats" is selected in the *Show* field.|

[comment]: # ({/6b4b49a5-27793c11})
