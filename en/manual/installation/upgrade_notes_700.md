[comment]: # ({95266075-2ef2416e})
# 11 Upgrade notes for 7.0.0

These notes are for upgrading from Zabbix 6.4.x to Zabbix 7.0.0. 

All notes are grouped into:

-   **Breaking changes** - changes that may break existing installations and other 
    critical information related to the upgrade process
-   **Other** - all remaining information describing the changes
    in Zabbix functionality

See also: 

-   [Upgrade procedure](/manual/installation/upgrade) for all relevant information about upgrading from versions before Zabbix 6.4.0;
-   [Upgrading HA cluster](/manual/concepts/server/ha#upgrading-ha-cluster) for instructions on upgrading servers in a **high-availability** (HA) cluster.


[comment]: # ({/95266075-2ef2416e})

[comment]: # ({5f77a7e6-6f14cd5e})

#### Upgrade process

To complete a successful Zabbix server upgrade on MySQL/MariaDB, you may require to set `GLOBAL log_bin_trust_function_creators = 1` in MySQL 
if binary logging is enabled, there are no superuser privileges and `log_bin_trust_function_creators = 1` is not set in MySQL configuration file. 

To set the variable using the MySQL console, run:

    mysql> SET GLOBAL log_bin_trust_function_creators = 1;

Once the upgrade has been successfully completed, this option can be disabled:

    mysql> SET GLOBAL log_bin_trust_function_creators = 0;

[comment]: # ({/5f77a7e6-6f14cd5e})

[comment]: # ({b7a15027-2a68033f})
## Breaking changes

[comment]: # ({/b7a15027-2a68033f})

[comment]: # ({2fe2b607-cdcdb920})
#### Server crash with TimescaleDB after upgrade to 7.0.1 from 7.0.0

Upgrading to Zabbix 7.0.1 (or later) from Zabbix 7.0.0 with TimescaleDB results in a server crash.
This issue is caused by a workaround to a compression job issue in the auditlog table in Zabbix 7.0 that irreversibly changes the compression policy of the auditlog table.

See [known issues](/manual/installation/known_issues#server-crash-with-timescaledb-after-upgrade-from-7.0) for details of fixing the auditlog table manually.

If you have not upgraded to Zabbix 7.0.0 yet, note that there should be no such issues for upgrades from pre-7.0 Zabbix versions to 7.0.1.
For upgrade instructions, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/2fe2b607-cdcdb920})

[comment]: # ({e69b2de0-4bb98944})
#### Database restore error with PostgreSQL/TimescaleDB after upgrade from 7.0.0-7.0.4

Using [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) to restore a PostgreSQL or TimescaleDB backup created in Zabbix 7.0.0-7.0.4 will result in a missing `base36_decode` function error, causing the restore to fail.
This error occurs when restoring a backup created with [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

See [known issues](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) for details on fixing this issue manually **before** creating the backup.

If you have not upgraded to Zabbix 7.0.0 yet, note that there should be no such issues for upgrades from pre-7.0 Zabbix versions to 7.0.5.
For upgrade instructions, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-4bb98944})

[comment]: # ({38033b0f-a197aafd})
#### Minimum required PHP version

The minimum required PHP version has been raised from 7.4.0 to 8.0.0.

[comment]: # ({/38033b0f-a197aafd})

[comment]: # ({d4fb7d9f-219ac1d4})

#### Remote commands on active agents

Remote commands now can also be executed on a 7.0 agent that is operating in active mode only.

Note that for scripts that are executed on an active agent only, it is likely that the default [server](/manual/appendix/config/zabbix_server#timeout) or [proxy](/manual/appendix/config/zabbix_proxy#timeout) timeout must be raised. 
The server/proxy timeout must be higher than the active check refresh frequency, otherwise the server/proxy timeout may be exceeded before the active agent even receives the script.

[comment]: # ({/d4fb7d9f-219ac1d4})

[comment]: # ({a3be5c67-9f3d525c})
#### Escaping of backslashes in history function parameters

Proper escaping of backslashes has been added in history function string parameters. 

As additional backslashes are added during the upgrade from pre-7.0 Zabbix versions, this leads to longer parameters which may result in broken trigger functions if the parameter length exceeds the maximum data size of 255 characters. 

To avoid this problem it is suggested to manually move long parameters into user macros before the upgrade.

Note that since Zabbix 7.0.11 additional checks for the resulting parameter length have been added for upgrades from pre-7.0 Zabbix versions. If the resulting length exceeds the maximum size, such parameters are **not upgraded** while printing a warning in the logs asking users to fix the listed parameters manually. 

See also [escaping-related upgrade issues](/manual/installation/known_issues/db_upgrade_escaping).

[comment]: # ({/a3be5c67-9f3d525c})

[comment]: # ({3d1c97f3-9d29bbc1})

#### Default location for Windows agent configuration file

The default location where Zabbix agent on Windows looks for the configuration file 
has been changed. Now the agent searches for it in the directory where the agent binary 
zabbix_agentd.exe is located (instead of `C:\zabbix_agentd.conf`, as previously).

Zabbix agent 2 on Windows already searched for the default configuration file in the 
directory where the binary zabbix_agent2.exe is located. However, in the new version 
the agent 2 expects the configuration file to be named `zabbix_agent2.conf` (instead of 
`zabbix_agent2.win.conf`)

See also: [Installing Zabbix agent on Windows](/manual/appendix/install/windows_agent).

[comment]: # ({/3d1c97f3-9d29bbc1})

[comment]: # ({6f2cc8c0-c498c55b})

#### Empty values allowed in agent 2 plugin configuration

Empty values are now allowed in plugin-related configuration parameters on Zabbix agent 2.

[comment]: # ({/6f2cc8c0-c498c55b})

[comment]: # ({92ca876a-190db5e1})
#### TimescaleDB 1.x no longer supported

Support of TimescaleDB 1.x has been removed.

[comment]: # ({/92ca876a-190db5e1})

[comment]: # ({c1564508-4eea0f2d})
#### Double precision data types on TimescaleDB

Before upgrading to Zabbix 7.0.0, it is necessary to manually upgrade TimescaleDB to use double precision data types if TimescaleDB is used with compression.
You can tell if TimescaleDB is not using double precision data types by the warning in the [System information](/manual/web_interface/frontend_sections/reports/status_of_zabbix) frontend section or Zabbix server log:
"Database is not upgraded to use double precision values. Support for the old numeric type will be removed in future versions."

For more information, see [Upgrading to numeric values of extended range](/manual/appendix/install/db_float_range).

[comment]: # ({/c1564508-4eea0f2d})

[comment]: # ({4b0423db-65428198})
#### Auditlog converted to hypertable on TimescaleDB

The `auditlog` table has been converted to hypertable on TimescaleDB in new installations to benefit from automatic partitioning on time (7 days by default) and better performance.

To successfully upgrade existing installations, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

See also: [Supported TimescaleDB versions](/manual/installation/requirements#third-party-external-surrounding-software)

[comment]: # ({/4b0423db-65428198})

[comment]: # ({abcdc9b8-0e322c4a})

#### Separate database table for proxies

Proxy records have been moved out of the `hosts` table and are now stored in the new `proxy` table. 

Also, operational data of proxies (such as last access, version, compatibility) have been moved out of the `host_rtdata` table and is now stored in the new `proxy_rtdata` table.

There is also a new **proxy** object in API. All operations with proxies should be updated to be done via this new proxy object.

[comment]: # ({/abcdc9b8-0e322c4a})

[comment]: # ({508d580f-d88d45c1})
#### Query execution timeout for database monitor items

Based on the changes to [item timeout configuration](#item-timeout-configuration-changes), both ODBC login timeout and query execution timeout for [database monitor](/manual/config/items/itemtypes/odbc_checks#item-configuration-in-zabbix-frontend) items are now limited to the *Timeout* parameter value set in the [item configuration](/manual/config/items/item#configuration) form.

[comment]: # ({/508d580f-d88d45c1})

[comment]: # ({d7b96324-176664ec})

#### Updated agent/agent2 items

-   [`wmi.get`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi-get) and [`wmi.getall`](/manual/config/items/itemtypes/zabbix_agent/win_keys#wmi-getall), 
when used with Zabbix agent 2, now return a JSON with boolean values represented as strings (for example, `"RealTimeProtectionEnabled": "True"` 
instead of `"RealTimeProtectionEnabled": true` returned previously) to match the output format of these items on Zabbix agent;
-   [`oracle.ts.stats`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.ts.stats) has a new **conname** parameter to specify the 
target container name. The JSON format of the returned data has been updated. When no **tablespace**, **type**, or **conname** is specified in the key parameters, 
the returned data will include an additional JSON level with the container name, allowing differentiation between containers.
-   [`net.dns.*`](/manual/config/items/itemtypes/zabbix_agent#net.dns) items can no longer be configured without the **name** parameter.
    Although always listed as mandatory, the **name** parameter, if omitted, would previously resolve to a default value (zabbix.com), which is no longer the case.

For the list of item changes that do no break compatibility, see [What's new in Zabbix 7.0.0](/manual/introduction/whatsnew700#items).

[comment]: # ({/d7b96324-176664ec})

[comment]: # ({977c7866-c8718bc7})
#### SNMP traps with Zabbix high availability

Zabbix now can read SNMP trap files from the correct place in case the active node is switched in a high-availability setup.

However, for this functionality to work it is required to update the time format in any bash, perl and SNMPTT scripts to "%Y-%m-%dT%H:%M:%S%z" (i.e. `2024-01-10T11:56:14+0300`).

[comment]: # ({/977c7866-c8718bc7})

[comment]: # ({f9e0b4f3-138b2aea})
#### Increased maximum size and number of dashboard widgets

The default width has been increased 3 times for all widgets. Note that if you are using custom widgets, you may have to update the respective [parameters](/manual/api/changes#dashboard) of the *manifest.json* file (for example, when configuring a customized [*Clock*](/manual/api/reference/dashboard/widget_fields/clock#configuring-a-clock-widget) widget, `width` is to be changed from `4` to `12`).

A widget may now be up to 72 columns in width (previously 24) and 1 to 64 rows in height (previously 2 to 32). The dashboard can therefore now hold up to 72 widgets horizontally.

[comment]: # ({/f9e0b4f3-138b2aea})

[comment]: # ({7a80acb5-bc34d016})
#### Item history and Plain text widgets

The new [*Item history*](/manual/web_interface/frontend_sections/dashboards/widgets/item_history) dashboard widget has replaced the *Plain text* widget, offering several improvements.

Unlike the *Plain Text* widget, which only displayed the latest item data in plain text, the *Item History* widget supports various display options for multiple item types (numeric, character, log, text, and binary).
For example, it can show progress bars or indicators, images for binary data types (useful for [browser items](/manual/config/items/itemtypes/browser)), and highlight text values (useful for [log file monitoring](/manual/config/items/itemtypes/log_items)).

After the upgrade, all previously configured *Plain text* widgets will be automatically replaced with *Item history* widgets, retaining the same configuration settings.
However, any API scripts [referencing the *Plain Text*](/manual/api/changes#dashboard) widget must be updated manually.

[comment]: # ({/7a80acb5-bc34d016})

[comment]: # ({d367a08d-c445e263})
#### Changes in the resolution of certain built-in macros after upgrade to 7.0.4

In Zabbix 7.0.4, the behavior of resolving the macros `{HOST.CONN}`, `{HOST.DNS}`, `{HOST.IP}`, `{EVENT.CAUSE.*}`, `{EVENT.TAGS.*}`, and `{EVENT.SYMPTOMS}` has been corrected for consistency with other built-in macros. Now, they will resolve to `*UNKNOWN*` if an error occurs while evaluating their value.

As a result of this change, to ensure proper functionality, it is necessary to update the media types for the following integrations: [iTop](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/itop?at=refs%2Fheads%2Frelease%2F7.0), [Jira Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [ManageEngine ServiceDesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/manageengine_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [SolarWinds Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/solarwinds?at=refs%2Fheads%2Frelease%2F7.0).

This change may also affect any custom scripts or integrations using the abovementioned macros.

[comment]: # ({/d367a08d-c445e263})

[comment]: # ({21c0d126-8e8f1e49})
#### API changes

See the list of [API changes](/manual/api/changes) in Zabbix 7.0.0.

[comment]: # ({/21c0d126-8e8f1e49})

[comment]: # ({d336b73c-57e1557d})
## Other

[comment]: # ({/d336b73c-57e1557d})

[comment]: # ({8d9b1c18-44c1c727})

#### Oracle DB deprecated

The support for Oracle as a backend database has been deprecated since Zabbix 7.0 
and is expected to be completely removed in future versions.

[comment]: # ({/8d9b1c18-44c1c727})

[comment]: # ({435ec039-f9952ef3})

#### Software update check

A software update check is now added by default to new and existing installations - Zabbix frontend will communicate to the public Zabbix endpoint to check for updates. 

You can disable this check by setting AllowSoftwareUpdateCheck=0 in server [configuration](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck).

[comment]: # ({/435ec039-f9952ef3})

[comment]: # ({a6913e68-48fce5e4})

#### Floating point values trimmed for integer items

Now, if a floating point value is received for an unsigned integer item, 
the value will be trimmed from the decimal part and saved as an integer. 
Previously a floating point value would make an integer item unsupported.

[comment]: # ({/a6913e68-48fce5e4})

[comment]: # ({da78c95b-a5652cca})
#### US time format

Time and date displays in the frontend now conform to the US standard time/date display 
when the default (en_US) frontend language is used.

|Before|Now|
|-----|-----|
|![](../../../assets/en/manual/introduction/time_before.png)|![](../../../assets/en/manual/introduction/us_time_now.png)|

[comment]: # ({/da78c95b-a5652cca})

[comment]: # ({208f7fe8-75f79e6e})

#### Asynchronous pollers

After the upgrade all agent, HTTP agent and `walk[OID]` SNMP checks will be moved to [asynchronous pollers](/manual/introduction/whatsnew700#asynchronous-pollers). Newly added `get[OID]` items use asynchronous pollers by default.

[comment]: # ({/208f7fe8-75f79e6e})

[comment]: # ({97641129-613d692d})

#### Detecting cURL library features at runtime

Previously cURL library features were detected at build time of Zabbix server, proxy or agent. If cURL features were upgraded, to make use of them the respective Zabbix component had to be recompiled.

Now only a restart is required for upgraded cURL library features to become available in Zabbix. Recompilation is no longer required. This is true for Zabbix server, proxy or agent.

In addition:

- Minimum required build-time cURL version was raised to 7.19.1;
- When being built Zabbix just checks if the cURL library is available (if requested) and satisfies the version requirement;
- When issuing a runtime cURL library error the version being in use will be added (e.g. "cURL library does not support SSL/TLS (using version 7.88.1)");
- When Zabbix server is started and SMTP authentication is logged it will write the availability of SMTP authentication of cURL library being used.

[comment]: # ({/97641129-613d692d})

[comment]: # ({9e953c13-6b4bbd0e})
#### Item timeout configuration changes

Upon upgrade, [global timeouts](/manual/web_interface/frontend_sections/administration/general#timeouts) for all supported item types will be set based on the [`Timeout`](/manual/appendix/config/zabbix_server#timeout) parameter value from the server configuration file.
If a proxy is configured, then, by default, it will use the server's global timeout settings.

When using an upgraded server (version 7.0.0 or newer) with an older proxy or agent, the proxy or agent will work as before:

- the proxy will use the [`Timeout`](/manual/appendix/config/zabbix_proxy#timeout) parameter from the proxy configuration file;
- the agent will use the [`Timeout`](/manual/appendix/config/zabbix_agentd#timeout) parameter from the agent configuration file.

The timeout parameters have been removed from the configuration files of [Modbus](/manual/appendix/config/zabbix_agent2_plugins/modbus_plugin) and [MQTT](/manual/appendix/config/zabbix_agent2_plugins/mqtt_plugin) plugins.
The request execution timeouts can now be set using the [item configuration](/manual/config/items/item#configuration) form.

[comment]: # ({/9e953c13-6b4bbd0e})

[comment]: # ({992fc84c-72d926a0})
#### Browser items

A new item type - [Browser item](/manual/config/items/itemtypes/browser) - has been added to Zabbix, enabling the monitoring of complex websites and web applications using a browser.
Browser items allow the execution of user-defined JavaScript code to simulate browser-related actions such as clicking, entering text, navigating through web pages, etc.

Additionally, this feature adds the following changes:

-   [Website by Browser](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/website_browser) template has been added to [templates out of the box](/manual/config/templates_out_of_the_box);
-   ITEM\_TYPE\_BROWSER (22) item type has been added to [template](/manual/xml_export_import/templates) or [host](/manual/xml_export_import/hosts) item, low-level discovery rule, and item prototype configuration export/import;
-   `StartBrowserPollers` and `WebDriverURL` Zabbix [server](/manual/appendix/config/zabbix_server#webdriverurl)/[proxy](/manual/appendix/config/zabbix_proxy#webdriverurl) configuration file parameters have been added;
-   Browser item timeout has been added to [proxy](/manual/distributed_monitoring/proxies#configuration) timeouts or [global](/manual/web_interface/frontend_sections/administration/general#timeouts) timeouts (if a proxy is not used);
-   `-w <webdriver url>` command-line parameter for enabling browser monitoring has been added to the [`zabbix_js` command-line utility](/manual/concepts/js).

[comment]: # ({/992fc84c-72d926a0})

[comment]: # ({4c12e57e-31ba4eba})

#### Concurrency in network discovery

In the new version the network discovery process has been reworked to allow concurrency between service checks. 
A new discovery manager process has been added along with a configurable number of discovery workers (or threads). The discovery manager 
processes discovery rules and creates a discovery job per each rule with tasks (service checks). The service checks are picked up and 
performed by the discovery workers.

The [StartDiscoverers](/manual/appendix/config/zabbix_server#startdiscoverers) parameter now determines the total number of available discovery workers for discovery. 
The default number of StartDiscoverers has been upped from 1 to 5, and the range from 0-250 to 0-1000. The `discoverer` processes from previous Zabbix versions have been dropped.

Additionally, the number of available workers per each rule is now configurable in the frontend. This parameter is optional. 
During the upgrade it will be set to "One" as in previous Zabbix versions. 

[comment]: # ({/4c12e57e-31ba4eba})

[comment]: # ({b23d45bf-62464d3d})
#### Icons replaced by fonts

All icons in the frontend have been switched from icon image sheets to fonts.

[comment]: # ({/b23d45bf-62464d3d})

[comment]: # ({1b037494-f0c57a0b})
#### Latest data filter

In *Monitoring* → [*Latest data*](/manual/web_interface/frontend_sections/monitoring/latest_data), the subfilter and data are no longer displayed by default if the filter is not set.
Note, however, that previously [saved filters](/manual/web_interface/frontend_sections/monitoring/latest_data#saving-filter) that were set using only the subfilter remain unaffected.
In such cases, the subfilter will remain visible, and data will be displayed even without the main filter being set.

[comment]: # ({/1b037494-f0c57a0b})

[comment]: # ({f835e1ac-c483ec8d})
#### Configuration parameters

The default value for several configuration parameters has been changed:

-    [BufferSize](/manual/appendix/config/zabbix_agent2#buffersize) configuration parameter for Zabbix agent 2 has been increased from 100 to 1000;
-    [Plugins.<PluginName>.System.Capacity](/manual/appendix/config/zabbix_agent2#plugins.systemcapacity) configuration parameter for Zabbix agent 2 has been increased from 100 to 1000 (maximum). Note that the parameter `Plugins.<PluginName>.Capacity`, deprecated in Zabbix 6.0, has been removed completely;
-    [StartAgents](/manual/appendix/config/zabbix_agentd#startagents) configuration parameter for Zabbix agent has been increased from 3 to 10. Note in packaging that for smaller systems (i.e. Raspberry Pi) the default value may remain 3.

These changes do not affect existing installations where these parameters are explicitly set.

[comment]: # ({/f835e1ac-c483ec8d})

[comment]: # ({846bc1f1-cf88e75a})
#### Aggregate calculations

Several aggregate functions have been updated. Now:

-   Aggregate functions now also support non-numeric types for calculation. This may be useful, for example, with the [count](/manual/appendix/functions/aggregate#count) and [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters) functions.
-   The [count](/manual/appendix/functions/aggregate#count) and [count_foreach](/manual/appendix/functions/aggregate/foreach#additional-parameters) aggregate functions support optional parameters *operator* and *pattern*, which can be used to fine-tune item filtering and only count values that match given criteria.
-   All [foreach functions](/manual/appendix/functions/aggregate/foreach) no longer include unsupported items in the count.
-   The function **[last_foreach](/manual/appendix/functions/aggregate/foreach#time-period)**, previously configured to ignore the time period argument, accepts it as an optional parameter.

[comment]: # ({/846bc1f1-cf88e75a})

[comment]: # ({b0ca8a5c-e970b3e1})
#### Old numeric (float) value type dropped

Since Zabbix 5.0, numeric (float) data type supports precision of approximately 15 digits and range from approximately -1.79E+308 to 1.79E+308.
The old numeric type was disabled but still supported. As of Zabbix 6.4, it was deprecated, and starting with Zabbix 7.0, it has been fully removed.

If your installation has not been upgraded to use numeric values of extended range, the following warning is displayed in *Reports* → [*System information*](/manual/web_interface/frontend_sections/reports/status_of_zabbix):
"Database history tables upgraded: No. Support for the old numeric type is deprecated. Please upgrade to numeric values of extended range".

When upgrading to Zabbix 7.0, the following databases are upgraded **automatically**:

-   MySQL
-   PostgreSQL/TimescaleDB (without compression)
-   Oracle

However, for Oracle, older MySQL versions, and large installations, it is recommended to upgrade the data type manually before upgrading to Zabbix 7.0.

For TimescaleDB with compression, the database must be upgraded **manually**.

For upgrade details, see [Upgrading to numeric values of extended range](/manual/appendix/install/db_float_range).

[comment]: # ({/b0ca8a5c-e970b3e1})

[comment]: # ({f79a9256-c9c41e36})
#### Setting Windows agent service startup type

The option to set the startup type of the Zabbix [agent](/manual/concepts/agent#options)/[agent 2](/manual/concepts/agent2#options) Windows service (`-S --startup-type`) has been added.
This option allows configuring the agent/agent 2 service to start automatically at Windows startup (`automatic`), after the automatically started services have completed startup (`delayed`), when started manually by a user or application (`manual`) or to disable the service entirely (`disabled`).

When performing [Windows agent installation from MSI](/manual/installation/install_from_packages/win_msi), the default startup type on Windows Server 2008/Vista and later versions is now `delayed` if not specified otherwise in the `STARTUPTYPE` [command-line parameter](/manual/installation/install_from_packages/win_msi#installation-from-command-line).
This improves the reliability and performance of the Zabbix agent/agent 2 Windows service, particularly during system restarts.

[comment]: # ({/f79a9256-c9c41e36})

[comment]: # ({0ddc32c5-560b5bde})
#### Templates

For new templates and changes to existing templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.0).

[comment]: # ({/0ddc32c5-560b5bde})

[comment]: # ({beb5a3c9-b676e1e0})
#### New directory structure for database-related files

When [installing Zabbix from packages](/manual/installation/install_from_packages) and preparing the database schema, the location of database-related files has changed to better correspond to the file structure in the sources:

-   **Base initialization files** (`schema.sql`, `data.sql`, `images.sql`) are located at the root of the database directory.
-   **Optional files/patches** for [upgrading database tables](/manual/appendix/install/db_primary_keys) are located in the `option-patches` directory.
-   **Database extensions and addons** are now subdirectories, named after the extension and located in the respective database directory.
-   **TimescaleDB-specific changes:**
    -   The abbreviation `tsdb` has been replaced by `timescaledb`.
    -   The `option-patches` directory includes `with-compression` and `without-compression` subdirectories;
        these contain optional files/patches for [upgrading database tables](/manual/appendix/install/db_primary_keys#postgresql-timescaledb) depending on [TimescaleDB compression](/manual/appendix/install/timescaledb#timescaledb-compression) settings.
    -   The hypertable schema creation file for TimescaleDB has been moved to `database/postgresql/timescaledb/schema.sql`.

Additionally, please note the following changes:

-   All `history_pk_*.sql` files have been renamed to `history_upgrade_*.sql`, and a `trends_upgrade.sql` file has been added to improve database upgrade scripts.
-   The `double.sql` file has been removed due to the [removal of old numeric (float) value type](#old-numeric-float-value-type-dropped).

Below is a comparison of the previous and current directory structure for MySQL and PostgreSQL databases.

```ini
# Previous:                                         # Current:

database                                            database
├── mysql                                           ├── mysql
│  ├── data.sql                                     │  ├── option-patches
│  ├── double.sql                                   │  │  └── history_upgrade_prepare.sql
│  ├── history_pk_prepare.sql                       │  ├── data.sql
│  ├── images.sql                                   │  ├── images.sql
│  └── schema.sql                                   │  └── schema.sql
│                                                   │
│                                                   │
├── postgresql                                      ├── postgresql
│  ├── tsdb_history_pk_upgrade_no_compression       │  ├── option-patches
│  │  ├── history_pk.sql                            │  │  └── history_upgrade_prepare.sql
│  │  ├── history_pk_log.sql                        │  ├── timescaledb
│  │  ├── history_pk_str.sql                        │  │  ├── option-patches
│  │  ├── history_pk_text.sql                       │  │  │  ├── with-compression
│  │  └── history_pk_uint.sql                       │  │  │  │  ├── history_upgrade.sql
│  ├── tsdb_history_pk_upgrade_with_compression     │  │  │  │  ├── history_upgrade_log.sql
│  │  ├── history_pk.sql                            │  │  │  │  ├── history_upgrade_str.sql
│  │  ├── history_pk_log.sql                        │  │  │  │  ├── history_upgrade_text.sql
│  │  ├── history_pk_str.sql                        │  │  │  │  ├── history_upgrade_uint.sql
│  │  ├── history_pk_text.sql                       │  │  │  │  └── trends_upgrade.sql
│  │  └── history_pk_uint.sql                       │  │  │  └── without-compression
│  ├── data.sql                                     │  │  │     ├── history_upgrade.sql
│  ├── double.sql                                   │  │  │     ├── history_upgrade_log.sql
│  ├── history_pk_prepare.sql                       │  │  │     ├── history_upgrade_str.sql
│  ├── images.sql                                   │  │  │     ├── history_upgrade_text.sql
│  ├── schema.sql                                   │  │  │     ├── history_upgrade_uint.sql
│  └── timescaledb.sql                              │  │  │     └── trends_upgrade.sql
│                                                   │  │  └── schema.sql
│                                                   │  ├── data.sql
│                                                   │  ├── images.sql
│                                                   │  └── schema.sql
├── ...                                             ├── ...
```

Please update your scripts, if any, containing references to the previous directory structure or files.

[comment]: # ({/beb5a3c9-b676e1e0})

[comment]: # ({1cac331c-dcc966d6})
#### JSON protocol for passive agent checks

A JSON-based protocol for [passive agent checks](/manual/appendix/items/activepassive#passive-checks) has been implemented. 

For compatibility with older agents, a failover to the old plaintext protocol has been added. If the agent returns "ZBX_NOTSUPPORTED", Zabbix will cache the interface as old protocol and retry the check by sending only the plaintext item key.

[Zabbix get](/manual/concepts/get) can now be run with a new option `-P --protocol <value>` where "value" is either: 

-   auto - connect using JSON protocol, fall back and retry with plaintext protocol (default); 
-   json - connect using JSON protocol key; 
-   plaintext - connect using plaintext protocol where just the item key is sent.

If an item key is not supported, Zabbix get will now return the exit code `1` instead of `0`.

[comment]: # ({/1cac331c-dcc966d6})
