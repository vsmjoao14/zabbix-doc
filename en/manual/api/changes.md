[comment]: # ({84ed4413-449ef1ba})
# Appendix 2. Changes from 6.4 to 7.0

[comment]: # ({/84ed4413-449ef1ba})

[comment]: # ({6b0a3b97-31b2151e})
## Backward incompatible changes

[comment]: # ({/6b0a3b97-31b2151e})

[comment]: # ({30fa3f1d-85956c2b})
#### alert

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `alert.get`: Added strict validation of the method parameters.

[comment]: # ({/30fa3f1d-85956c2b})

[comment]: # ({23ed6447-efc951bf})
#### authentication

[ZBXNEXT-8880](https://support.zabbix.com/browse/ZBXNEXT-8880) Properties `http_auth_enabled`, `http_login_form`, `http_strip_domains`, `http_case_sensitive` will be available only if `$ALLOW_HTTP_AUTH` is enabled in the [frontend configuration file](/manual/installation/frontend#install) (*zabbix.conf.php*).

[comment]: # ({/23ed6447-efc951bf})

[comment]: # ({a0b829da-b364b519})
#### connector

[ZBXNEXT-8735](https://support.zabbix.com/browse/ZBXNEXT-8735) Added new property `item_value_type`, which is supported if `data_type` is set to "Item values" (0).<br>
[ZBXNEXT-8735](https://support.zabbix.com/browse/ZBXNEXT-8735) Added new property `attempt_interval`, which is supported if `max_attempts` is greater than 1.

[comment]: # ({/a0b829da-b364b519})

[comment]: # ({cedf9b95-95751b30})
#### dashboard

[ZBXNEXT-8316](https://support.zabbix.com/browse/ZBXNEXT-8316), [ZBXNEXT-9193](https://support.zabbix.com/browse/ZBXNEXT-9193), [ZBX-24488](https://support.zabbix.com/browse/ZBX-24488), [ZBX-24490](https://support.zabbix.com/browse/ZBX-24490) Renamed [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type `plaintext` to [`itemhistory`](/manual/api/reference/dashboard/widget_fields/item_history), replaced its dashboard widget fields `itemids.0`, `style`, `show_as_html` with `columns.0.itemid`, `layout`, `columns.0.display`, and added new dashboard widget fields.<br>
[ZBXNEXT-8496](https://support.zabbix.com/browse/ZBXNEXT-8496) Replaced dashboard widget fields `columns.0.timeshift`, `columns.0.aggregate_interval` with `columns.0.time_period._reference`, `columns.0.time_period.from`, `columns.0.time_period.from` in [`tophosts`](/manual/api/reference/dashboard/widget_fields/top_hosts#item-value) widget.<br>
[ZBXNEXT-2299](https://support.zabbix.com/browse/ZBXNEXT-2299) Replaced dashboard widget field `unacknowledged` with two new fields `acknowledgement_status` and `acknowledged_by_me` in [`problems`](/manual/api/reference/dashboard/widget_fields/problems#parameters) widget.<br>
[ZBXNEXT-8245](https://support.zabbix.com/browse/ZBXNEXT-8245) Removed dashboard widget field `adv_conf` in [`clock`](/manual/api/reference/dashboard/widget_fields/clock#parameters) and [`item`](/manual/api/reference/dashboard/widget_fields/item_value#parameters) widgets.<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Changed dashboard widget field naming: complex data fields renamed from `str.str.index1.index2` to `str.index1.str.index2` (e.g. `thresholds.0.threshold.1`, `ds.0.hosts.1`); fields referencing database objects renamed from `str` to `str.index1` (e.g. `itemid.0`, `severities.0`).<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Replaced dashboard widget field `filter_widget_reference` with `sysmapid._reference`, and removed field `source_type` in [`map`](/manual/api/reference/dashboard/widget_fields/map#parameters) widget.<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Replaced dashboard widget field `dynamic` with `override_hostid._reference` in [`gauge`](/manual/api/reference/dashboard/widget_fields/gauge#parameters), [`graph`](/manual/api/reference/dashboard/widget_fields/graph_classic#parameters), [`graphprototype`](/manual/api/reference/dashboard/widget_fields/graph_prototype#parameters), [`item`](/manual/api/reference/dashboard/widget_fields/item_value#parameters), [`plaintext`](/manual/api/reference/dashboard/widget_fields/plain_text#parameters), and [`url`](/manual/api/reference/dashboard/widget_fields/url#parameters) widgets.<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Replaced dashboard widget fields `graph_time` with `time_period._reference`, `time_from` with `time_period.from`, `time_to` with `time_period.to` in [`svggraph`](/manual/api/reference/dashboard/widget_fields/graph#time-period) widget.<br>
[ZBXNEXT-9044](https://support.zabbix.com/browse/ZBXNEXT-9044) Changed the value range of the dashboard widget parameters `x` (from 0-23 to 0-71 ) and `y` (from 0-62 to 0-63) as well as `width` (from 1-24 to 1-72) and `height` (from 2-32 to 1-64).

[comment]: # ({/cedf9b95-95751b30})

[comment]: # ({c8973188-383f1201})
#### discoveryrule

[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) `discoveryrule.get`, `discoveryrule.create`, `discoveryrule.update`: The properties `headers` and `query_fields` changed from name-indexed object to array of objects with separate `name` and `value` properties.

[comment]: # ({/c8973188-383f1201})

[comment]: # ({b560cf78-0474bdd2})
#### event

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `event.get`: Added strict validation of the method parameters.

[comment]: # ({/b560cf78-0474bdd2})

[comment]: # ({235ed406-01})
#### host

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) The `proxyid` property is now *required* if `monitored_by` is set to "Proxy"; API requests using `proxyid` must now also use `monitored_by`.<br>
[ZBXNEXT-5878](https://support.zabbix.com/browse/ZBXNEXT-5878) `host.create`, `host.update`, `host.massAdd`, `host.massUpdate`, `host.massRemove`: Added strict validation of the `groups`, `macros`, `tags`, `templates` parameters.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) `host.get`: Removed support for parameter `proxy_hosts`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renamed property `proxy_hostid` to `proxyid`.

[comment]: # ({/235ed406-01})

[comment]: # ({01819fdb-dd74d60f})
#### hostgroup

[ZBXNEXT-8702](https://support.zabbix.com/browse/ZBXNEXT-8702) `hostgroup.get`: Renamed parameters `selectHostPrototype` to `selectHostPrototypes`, `selectDiscoveryRule` to `selectDiscoveryRules`, `selectGroupDiscovery` to `selectGroupDiscoveries`; now each parameter will return an array of objects instead of an object.<br>
[ZBXNEXT-8702](https://support.zabbix.com/browse/ZBXNEXT-8702) `hostgroup.get`: Renamed output properties `hostPrototype` to `hostPrototypes`, `discoveryRule` to `discoveryRules`, `groupDiscovery` to `groupDiscoveries`.<br>
[ZBXNEXT-8702](https://support.zabbix.com/browse/ZBXNEXT-8702) `hostgroup.get`: Removed support for `groupid` property in `selectGroupDiscoveries` (previously - `selectGroupDiscovery`) parameter.

[comment]: # ({/01819fdb-dd74d60f})

[comment]: # ({332905dd-b81a72b6})
#### item

[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) The `params` property is now *required* for preprocessing steps of the type "Check for not supported value".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) `item.get`, `item.create`, `item.update`: The properties `headers` and `query_fields` changed from name-indexed object to array of objects with separate `name` and `value` properties.

[comment]: # ({/332905dd-b81a72b6})

[comment]: # ({2f0f26db-3e9dc0a1})
#### item prototype

[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) The `params` property is now *required* for preprocessing steps of the type "Check for not supported value".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) `itemprototype.get`, `itemprototype.create`, `itemprototype.update`: The properties `headers` and `query_fields` changed from name-indexed object to array of objects with separate `name` and `value` properties.

[comment]: # ({/2f0f26db-3e9dc0a1})

[comment]: # ({3c7e84fe-cbb5eef6})
#### problem

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `problem.get`: Added strict validation of the method parameters.

[comment]: # ({/3c7e84fe-cbb5eef6})

[comment]: # ({a0719a9d-7962ef15})
#### proxy

[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Removed `interface` and `auto_compress` object properties.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Added `address` and `port` properties for passive Zabbix Proxies.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renamed properties `host` to `name`, `status` to `operating_mode`, `proxy_address` to `allowed_addresses`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Changed `operating_mode` (previously - `status`) property values (0 - active proxy, 1 - passive proxy) .<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) `proxy.get`: Removed support for parameter `selectInterface`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) `proxy.create` and `proxy.update`: Removed support for parameter `interface`.

[comment]: # ({/a0719a9d-7962ef15})

[comment]: # ({f980d700-1f80ea40})
#### script

[ZBXNEXT-8880](https://support.zabbix.com/browse/ZBXNEXT-8880) `script.create` and `script.update`: Parameter `execute_on` value "1" (run on Zabbix server) will be supported only if execution of global scripts is enabled on Zabbix server.<br>
[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) `script.getscriptsbyhosts`: Method no longer accepts array of host IDs. It now accepts object with the following parameters `hostid`, `scriptid`, `manualinput`.<br>
[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) `script.getscriptsbyevents`: Method no longer accepts array of event IDs. It now accepts object with the following parameters `eventid`, `scriptid`, `manualinput`.

[comment]: # ({/f980d700-1f80ea40})

[comment]: # ({cd50f03f-af018194})
#### task

[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renamed property `proxy_hostid` to `proxyid`.

[comment]: # ({/cd50f03f-af018194})

[comment]: # ({49abb3f9-46efd016})
#### templatedashboard

[ZBXNEXT-9044](https://support.zabbix.com/browse/ZBXNEXT-9044) Changed the value range of the dashboard widget parameters `x` (from 0-23 to 0-71 ) and `y` (from 0-62 to 0-63) as well as `width` (from 1-24 to 1-72) and `height` (from 2-32 to 1-64).

[comment]: # ({/49abb3f9-46efd016})

[comment]: # ({1b49363d-b2bbabb8})
#### user

[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `user.update`: Property `userdirectoryid` for user is made read-only.<br>
[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `user.get`: Added new read-only property `userdirectory_mediaid` for media created by provision action.

[comment]: # ({/1b49363d-b2bbabb8})

[comment]: # ({af6acbdc-6a64014a})
#### userdirectory

[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `userdirectory.create`, `userdirectory.update`: Added new properties to media mappings - `active`, `severity`, `period`.

[comment]: # ({/af6acbdc-6a64014a})

[comment]: # ({cb67dfe4-0427c4b2})
#### usergroup

[ZBXNEXT-8760](https://support.zabbix.com/browse/ZBXNEXT-8760) `usergroup.update`: Added restriction on changes of group users for provisioned users.

[comment]: # ({/cb67dfe4-0427c4b2})

[comment]: # ({b1a9cda4-5b2db1cc})
## Other changes and bug fixes

[comment]: # ({/b1a9cda4-5b2db1cc})

[comment]: # ({56bf642c-1bc1440c})
#### action

[ZBXNEXT-6524](https://support.zabbix.com/browse/ZBXNEXT-6524) Added support of two new values in `operationtype` property (13 - Add host tags, 14 - Remove host tags) and new property `optag` for two `eventsource` action types (1 - Discovery, 2 - Autoregistration) available only in the `operations` property.<br>
[ZBX-21850](https://support.zabbix.com/browse/ZBX-21850) `action.get`: Filter conditions will be sorted in the order of their placement in the formula.

[comment]: # ({/56bf642c-1bc1440c})

[comment]: # ({04844872-10f76184})
#### auditlog

[ZBXNEXT-8541](https://support.zabbix.com/browse/ZBXNEXT-8541) Added new [audit log](/manual/api/reference/auditlog/object#audit-log) entry action (12 - Push) and resource type (53 - History).

[comment]: # ({/04844872-10f76184})

[comment]: # ({9cb43239-61ca49d7})
#### authentication

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Added new properties `mfa_status` and `mfaid`.

[comment]: # ({/9cb43239-61ca49d7})

[comment]: # ({86899840-001})
#### correlation

[ZBX-21850](https://support.zabbix.com/browse/ZBX-21850) `correlation.get`: Filter conditions will be sorted in the order of their placement in the formula.

[comment]: # ({/86899840-001})

[comment]: # ({438e2f11-aaa80c84})
#### dashboard

[ZBXNEXT-8956](https://support.zabbix.com/browse/ZBXNEXT-8956) Added new dashboard widget fields `groupids._reference`, `hostids._reference`, `itemid._reference`, `graphid._reference`, `reference` in multiple widgets.<br>
[ZBXNEXT-9057](https://support.zabbix.com/browse/ZBXNEXT-9057) Added new dashboard widget field `show_software_update_check_details` in [`systeminfo`](/manual/api/reference/dashboard/widget_fields/system) widget.<br>
[ZBXNEXT-8686](https://support.zabbix.com/browse/ZBXNEXT-8686) Added new [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type [`itemnavigator`](/manual/api/reference/dashboard/widget_fields/item_navigator).<br>
[ZBXNEXT-8685](https://support.zabbix.com/browse/ZBXNEXT-8685) Added new [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type [`hostnavigator`](/manual/api/reference/dashboard/widget_fields/host_navigator).<br>
[ZBXNEXT-8683](https://support.zabbix.com/browse/ZBXNEXT-8683) Added new [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type [`honeycomb`](/manual/api/reference/dashboard/widget_fields/honeycomb).<br>
[ZBXNEXT-8907](https://support.zabbix.com/browse/ZBXNEXT-8907) Added new dashboard widget field `legend_lines_mode` in [`graph`](/manual/api/reference/dashboard/widget_fields/graph#legend) widget.<br>
[ZBXNEXT-8496](https://support.zabbix.com/browse/ZBXNEXT-8496) Added new dashboard widget fields `aggregate_function`, `history`, `time_period._reference`, `time_period.from`, `time_period.from` in [`item`](/manual/api/reference/dashboard/widget_fields/item_value#advanced-configuration) widget.<br>
[ZBXNEXT-7736](https://support.zabbix.com/browse/ZBXNEXT-7736) Added new dashboard widget field `interface_type` value (5 - Zabbix Agent(active checks)) in [`hostavail`](/manual/api/reference/dashboard/widget_fields/host_availability#parameters) widget.<br>
[ZBXNEXT-7736](https://support.zabbix.com/browse/ZBXNEXT-7736) Added new dashboard widget field `only_totals` in [`hostavail`](/manual/api/reference/dashboard/widget_fields/host_availability#parameters) widget.<br>
[ZBXNEXT-7687](https://support.zabbix.com/browse/ZBXNEXT-7687) Added new dashboard widget field `maintenance` in [`tophosts`](/manual/api/reference/dashboard/widget_fields/top_hosts#parameters) widget.<br>
[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) Added new [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type [`toptriggers`](/manual/api/reference/dashboard/widget_fields/top_triggers).<br>
[ZBXNEXT-743](https://support.zabbix.com/browse/ZBXNEXT-743) Added new [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type [`gauge`](/manual/api/reference/dashboard/widget_fields/gauge).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331), [ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145), [ZBXNEXT-8908](https://support.zabbix.com/browse/ZBXNEXT-8908), [ZBXNEXT-8907](https://support.zabbix.com/browse/ZBXNEXT-8907) Added new [dashboard widget](/manual/api/reference/dashboard/object#dashboard-widget) type [`piechart`](/manual/api/reference/dashboard/widget_fields/pie_chart).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331) Added new dashboard widget field `legend_aggregation` in [`graph`](/manual/api/reference/dashboard/widget_fields/graph#legend) widget.<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Added new dashboard widget field `reference` in [`svggraph`](/manual/api/reference/dashboard/widget_fields/graph#parameters), [`graph`](/manual/api/reference/dashboard/widget_fields/graph_classic#parameters), and [`graphprototype`](/manual/api/reference/dashboard/widget_fields/graph_prototype#parameters) widgets.<br>
[ZBXNEXT-8145](https://support.zabbix.com/browse/ZBXNEXT-8145) Added new dashboard widget fields `time_period._reference`, `time_period.from`, `time_period.to` in [`actionlog`](/manual/api/reference/dashboard/widget_fields/action_log#parameters), [`graph`](/manual/api/reference/dashboard/widget_fields/graph_classic#parameters), [`graphprototype`](/manual/api/reference/dashboard/widget_fields/graph_prototype#parameters), and [`toptriggers`](/manual/api/reference/dashboard/widget_fields/top_triggers#parameters) widgets.

[comment]: # ({/438e2f11-aaa80c84})

[comment]: # ({a097d415-52e7c953})
#### dcheck

[ZBXNEXT-8079](https://support.zabbix.com/browse/ZBXNEXT-8079) Added new property `allow_redirect`.

[comment]: # ({/a097d415-52e7c953})

[comment]: # ({b225b176-cc11582c})
#### discoveryrule

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Added new LLD rule `type` (22 - Browser).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Added new [LLD rule preprocessing](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing) type "SNMP get value" (30).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Property `timeout` is now also supported if item `type` is set to "SNMP agent" (20) and `snmp_oid` starts with "`get[`".<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Property `timeout` is now supported if item `type` is set to "Zabbix agent" (0), "Simple check" (3) and `key_` does not start with "`vmware.`" and "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "SNMP agent" (20) and `snmp_oid` starts with "`walk[`".<br>
[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) Added support for [LLD rule preprocessing](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing) type "Matches regular expression" (14).<br>
[ZBXNEXT-6986](https://support.zabbix.com/browse/ZBXNEXT-6986) Deprecated method `discoveryrule.copy`.<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) It is now possible to store more data for the `query_fields` property, have repeated `header` and `query_fields` entries.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) Added new properties `lifetime_type`, `enabled_lifetime` and `enabled_lifetime_type`.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) Changed default value of `lifetime` parameter from `30d` to `7d`.<br>
[ZBX-21850](https://support.zabbix.com/browse/ZBX-21850) `discoveryrule.get`: Filter conditions will be sorted in the order of their placement in the formula.

[comment]: # ({/b225b176-cc11582c})

[comment]: # ({c1a8b8de-ab579aa8})
#### drule

[ZBXNEXT-2732](https://support.zabbix.com/browse/ZBXNEXT-2732) Added new property `concurrency_max`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Renamed `proxy_hostid` to `proxyid`

[comment]: # ({/c1a8b8de-ab579aa8})

[comment]: # ({171c7e28-47d4e279})
#### event

[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `event.get`: Added new parameters `selectAcknowledges`, `selectAlerts`, `trigger_severities`, and `groupBy`.<br>
[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) `event.get`: Deprecated parameters `select_acknowledges` and `select_alerts`.<br>
[ZBXNEXT-2299](https://support.zabbix.com/browse/ZBXNEXT-2299), [ZBX-23240](https://support.zabbix.com/browse/ZBX-23240) `event.get`: Added new parameters `action` and `action_userids`.

[comment]: # ({/171c7e28-47d4e279})

[comment]: # ({9cb4e4c6-891011})
#### graph

[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `graph.get`: Method now also supports `status` property if `selectGraphDiscovery` parameter is used.

[comment]: # ({/9cb4e4c6-891011})

[comment]: # ({26ddd08b-763abee9})
#### history

[ZBXNEXT-9193](https://support.zabbix.com/browse/ZBXNEXT-9193) `history.get`: Parameter `sortfield` now supports `ns`.<br>
[ZBXNEXT-8541](https://support.zabbix.com/browse/ZBXNEXT-8541) Added new method `history.push`.

[comment]: # ({/26ddd08b-763abee9})

[comment]: # ({0b379b2e-3b6c865e})
#### host

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Added new properties `monitored_by` and `proxy_groupid`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Added new read-only property `assigned_proxyid`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) `host.get`: Added new parameter `proxy_groupids`.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `host.get`: Method now also supports `status`, `ts_disable` and `disable_source` properties if `selectHostDiscovery` parameter is used.

[comment]: # ({/0b379b2e-3b6c865e})

[comment]: # ({68736bb7-6789})
#### hostgroup

[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `hostgroup.get`: Method now also supports `status` property if `selectGroupDiscoveries` parameter is used.

[comment]: # ({/68736bb7-6789})

[comment]: # ({88718f42-26be701c})
#### hostprototype

[ZBX-23284](https://support.zabbix.com/browse/ZBX-23284) `hostprototype.get`, `hostprototype.update`: returned support for `group_prototypeid` property of Group prototype objects.

[comment]: # ({/88718f42-26be701c})

[comment]: # ({f82776a1-6d979f98})
#### item

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Added new item `type` (22 - Browser).<br>
[ZBXNEXT-7460](https://support.zabbix.com/browse/ZBXNEXT-7460) Added new read-only property `name_resolved`.<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Added new [item preprocessing](/manual/api/reference/item/object#item-preprocessing) type "SNMP get value" (30).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Property `timeout` is now also supported if item `type` is set to "SNMP agent" (20) and `snmp_oid` starts with "`get[`".<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Property `timeout` is now supported if item `type` is set to "Zabbix agent" (0), "Simple check" (3) and `key_` does not start with "`vmware.`" and "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "SNMP agent" (20) and `snmp_oid` starts with "`walk[`".<br>
[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) Added *scope* and *pattern* components to parameters for steps of the type "Check for not supported value".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) It is now possible to store more data for the `query_fields` property, have repeated `header` and `query_fields` entries.<br>
[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `item.get`: Method now also supports `status`, `ts_disable` and `disable_source` properties if `selectItemDiscovery` parameter is used.

[comment]: # ({/f82776a1-6d979f98})

[comment]: # ({97945dc0-fd563439})
#### item prototype

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Added new item prototype `type` (22 - Browser).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Added new [item prototype preprocessing](/manual/api/reference/itemprototype/object#item-prototype-preprocessing) type "SNMP get value" (30).<br>
[ZBXNEXT-8645](https://support.zabbix.com/browse/ZBXNEXT-8645) Property `timeout` is now also supported if item `type` is set to "SNMP agent" (20) and `snmp_oid` starts with "`get[`".<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Property `timeout` is now supported if item `type` is set to "Zabbix agent" (0), "Simple check" (3) and `key_` does not start with "`vmware.`" and "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "SNMP agent" (20) and `snmp_oid` starts with "`walk[`".<br>
[ZBXNEXT-7726](https://support.zabbix.com/browse/ZBXNEXT-7726) Added *scope* and *pattern* components to parameters for steps of the type "Check for not supported value".<br>
[ZBXNEXT-7578](https://support.zabbix.com/browse/ZBXNEXT-7578) It is now possible to store more data for the `query_fields` property, have repeated `header` and `query_fields` entries.

[comment]: # ({/97945dc0-fd563439})

[comment]: # ({4621c745-b6c35f85})
#### mediatype

[ZBXNEXT-4165](https://support.zabbix.com/browse/ZBXNEXT-4165) `mediatype.get`: Added new parameter `selectActions`.<br>
[ZBXNEXT-9138](https://support.zabbix.com/browse/ZBXNEXT-9138) `mediatype.get`, `mediatype.create`, `mediatype.update`: Added new property `message_format`.<br>
[ZBXNEXT-9138](https://support.zabbix.com/browse/ZBXNEXT-9138) `mediatype.get`, `mediatype.create`, `mediatype.update`: Deprecated property `content_type`.

[comment]: # ({/4621c745-b6c35f85})

[comment]: # ({24c8dcf7-4e636acc})
#### mfa

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Added new [MFA](/manual/api/reference/mfa) API with methods `mfa.create`, `mfa.update`, `mfa.get`, `mfa.delete`.

[comment]: # ({/24c8dcf7-4e636acc})

[comment]: # ({4580a446-18338e51})
#### problem

[ZBXNEXT-2299](https://support.zabbix.com/browse/ZBXNEXT-2299), [ZBX-23240](https://support.zabbix.com/browse/ZBX-23240) `problem.get`: Added new parameters `action` and `action_userids`.

[comment]: # ({/4580a446-18338e51})

[comment]: # ({2fe51a86-570a90cb})
#### proxy

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Added new property `timeout_browser`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Added new read-only property `state`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) `proxy.get`: Added new parameters `proxy_groupids`, `selectAssignedHosts` and `selectProxyGroup`.<br>
[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) `proxy.get`: Parameter `selectHosts` now supports `count`.<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Added new properties `custom_timeouts`, `timeout_zabbix_agent`, `timeout_simple_check`, `timeout_snmp_agent`, `timeout_external_check`, `timeout_db_monitor`, `timeout_http_agent`, `timeout_ssh_agent`, `timeout_telnet_agent`, `timeout_script`.<br>
[ZBXNEXT-8500](https://support.zabbix.com/browse/ZBXNEXT-8500) Added `address` and `port` properties for passive Zabbix proxies.

[comment]: # ({/2fe51a86-570a90cb})

[comment]: # ({9fc47c1c-970ba824})
#### proxygroup

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Added new [proxygroup](/manual/api/reference/proxygroup) API.

[comment]: # ({/9fc47c1c-970ba824})

[comment]: # ({3585dff9-c5b30209})
#### role

[ZBXNEXT-8758](https://support.zabbix.com/browse/ZBXNEXT-8758) Added new [UI element](/manual/api/reference/role/object#ui-element) `administration.proxy_groups`.

[comment]: # ({/3585dff9-c5b30209})

[comment]: # ({a7912397-e550011e})
#### script

[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) Added new properties `manualinput`, `manualinput_prompt`, `manualinput_validator`, `manualinput_validator_type`, `manualinput_default_value`.<br>
[ZBXNEXT-8121](https://support.zabbix.com/browse/ZBXNEXT-8121) `script.execute`: Added new parameter `manualinput`.

[comment]: # ({/a7912397-e550011e})

[comment]: # ({c144b3e1-3ee504f6})
#### settings

[ZBXNEXT-9150](https://support.zabbix.com/browse/ZBXNEXT-9150) Added new property `timeout_browser`.<br>
[ZBXNEXT-8837](https://support.zabbix.com/browse/ZBXNEXT-8837) Added new property `auditlog_mode`.<br>
[ZBXNEXT-1096](https://support.zabbix.com/browse/ZBXNEXT-1096) Added new properties `timeout_zabbix_agent`, `timeout_simple_check`, `timeout_snmp_agent`, `timeout_external_check`, `timeout_db_monitor`, `timeout_http_agent`, `timeout_ssh_agent`, `timeout_telnet_agent`, `timeout_script`.

[comment]: # ({/c144b3e1-3ee504f6})

[comment]: # ({d0b77ac7-5ef3e354})
#### templatedashboard

[ZBXNEXT-8686](https://support.zabbix.com/browse/ZBXNEXT-8686) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) type `itemnavigator`.<br>
[ZBXNEXT-8685](https://support.zabbix.com/browse/ZBXNEXT-8685) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) type `hostnavigator`.<br>
[ZBXNEXT-8683](https://support.zabbix.com/browse/ZBXNEXT-8683) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) type `honeycomb`.<br>
[ZBXNEXT-6974](https://support.zabbix.com/browse/ZBXNEXT-6974) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) type `toptriggers`.<br>
[ZBXNEXT-743](https://support.zabbix.com/browse/ZBXNEXT-743) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) type `gauge`.<br>
[ZBXNEXT-8086](https://support.zabbix.com/browse/ZBXNEXT-8079) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) types `actionlog`, `dataover`, `discovery`, `favgraphs`, `favmaps`, `hostavail`, `map`, `navtree`, `problemhosts`, `problems`, `problemsbysv`, `slareport`, `svggraph`, `systeminfo`, `tophosts`, `trigover`, `web`.<br>
[ZBXNEXT-8086](https://support.zabbix.com/browse/ZBXNEXT-8079) Added new [template dashboard widget field](/manual/api/reference/templatedashboard/object#template-dashboard-widget-field) types (8 - Map, 9 - Service, 10 - SLA, 11 - User, 12 - Action, 13 - Media type).<br>
[ZBXNEXT-8331](https://support.zabbix.com/browse/ZBXNEXT-8331) Added new [template dashboard widget](/manual/api/reference/templatedashboard/object#template-dashboard-widget) type `piechart`.

[comment]: # ({/d0b77ac7-5ef3e354})

[comment]: # ({a79d3656-78910})
#### trigger

[ZBXNEXT-2020](https://support.zabbix.com/browse/ZBXNEXT-2020) `trigger.get`: Method now also supports `status`, `ts_disable` and `disable_source` properties if `selectTriggerDiscovery` parameter is used.

[comment]: # ({/a79d3656-78910})

[comment]: # ({e39ed218-a985edf6})
#### user

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Added new method `user.resettotp`.<br>
[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) `user.login`: Method now also returns `mfaid` if `userData` parameter is used.

[comment]: # ({/e39ed218-a985edf6})

[comment]: # ({404eb29c-22f343da})
#### usergroup

[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) Added new properties `mfa_status` and `mfaid`.<br>
[ZBXNEXT-6876](https://support.zabbix.com/browse/ZBXNEXT-6876) `usergroup.get`: Added new parameters `mfa_status` and `mfaids`.

[comment]: # ({/404eb29c-22f343da})
