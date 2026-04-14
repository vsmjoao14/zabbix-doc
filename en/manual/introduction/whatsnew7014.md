[comment]: # ({5e1e3ceb-e03ef403})
# 19 What's new in Zabbix 7.0.14

[comment]: # ({/5e1e3ceb-e03ef403})

[comment]: # ({d356ad7d-f5a3f2f9})
#### SNMP walk and get retries increased

[SNMP agent](/manual/config/items/itemtypes/snmp) `walk` and `get` items now make up to 5 retries (instead of 1) to retrieve all values if previous attempts time out or fail.
Each retry resets the timeout and resumes from the last successful request, improving data reliability in case of packet loss or delayed responses during SNMP data collection.

Consider setting a low timeout in the [item configuration](/manual/config/items/item#configuration) form to avoid long delays if the device is unreachable (e.g., 3-second timeout can result in 15-second wait time).

[comment]: # ({/d356ad7d-f5a3f2f9})

[comment]: # ({4cb4dedf-9e703ee5})
#### Server/proxy preprocessing diagnostic information

Top items sections sorted by the received value number and size have been added to the preprocessing section of server/proxy runtime diagnostic information (accessed by running the `diaginfo` runtime command).

[comment]: # ({/4cb4dedf-9e703ee5})

[comment]: # ({2c6ac456-8b3f0169})
#### Webhook integrations updated

The following out-of-the-box webhooks have been updated, with changes reflected in the documentation:

-   [OTRS CE](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/otrs_ce/README.md?at=refs%2Fheads%2Frelease%2F7.0) - ticket type parameter and missing web service file added.
-   [Telegram](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/telegram/README.md?at=refs%2Fheads%2Frelease%2F7.0) - support for supergroup topics added.

[comment]: # ({/2c6ac456-8b3f0169})

[comment]: # ({dc64ec0b-4211896c})
#### Oracle Database plugin for Zabbix agent 2 updated

The [Oracle Database plugin](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/oracle?at=refs%2Fheads%2Frelease%2F7.0) for Zabbix agent 2 now supports both the container name and container ID in the `conname` parameter of the `oracle.ts.stats key`.

[comment]: # ({/dc64ec0b-4211896c})

[comment]: # ({bbad155c-d1b0fd3a})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.14).

[comment]: # ({/bbad155c-d1b0fd3a})

[comment]: # ({15241645-80a99c1d})
## Widgets

[comment]: # ({/15241645-80a99c1d})

[comment]: # ({856170c0-1d09b783})
#### Dynamic unit size in Clock widget

The [Clock](/manual/web_interface/frontend_sections/dashboards/widgets/clock) widget's digital clock information unit (date, time, time zone) size now dynamically adjusts to fill all available space based on displayed units, widget size, and display scaling.
Configuration parameters for setting the unit size have been removed.

[comment]: # ({/856170c0-1d09b783})
