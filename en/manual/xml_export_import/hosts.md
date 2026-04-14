[comment]: # ({8b893994-ae6d2ebd})
# 4 Hosts

[comment]: # ({/8b893994-ae6d2ebd})

[comment]: # ({45b081d7-907c3faa})
#### Overview

Hosts are [exported](/manual/xml_export_import) with many related objects and object relations.

Host export contains:

-   Linked [host groups](/manual/xml_export_import/hostgroups)
-   Host data
-   Template linkage
-   Host group linkage
-   Host interfaces
-   Directly linked items
-   Directly linked triggers
-   Directly linked discovery rules with all prototypes
-   Directly linked web scenarios
-   Host macros
-   Host inventory data
-   Value maps
-   Linked [graphs](/manual/xml_export_import/hosts#host-graphs)

[comment]: # ({/45b081d7-907c3faa})

[comment]: # ({ec949d61-55d6da26})
#### Exporting

To export hosts, do the following:

1. Go to *Data collection* → *Hosts*.
2. Mark the checkboxes of the hosts to export.
3. Click *Export* below the list.

![](../../../assets/en/manual/xml_export_import/export_hosts.png)

Depending on the selected format, hosts are exported to a local file with a default name:

-   `zabbix_export_hosts.yaml` - in YAML export (default option for export);
-   `zabbix_export_hosts.xml` - in XML export;
-   `zabbix_export_hosts.json` - in JSON export.

[comment]: # ({/ec949d61-55d6da26})

[comment]: # ({d8090da8-158cdcbf})
#### Importing

To import hosts, do the following:

1. Go to *Data collection* → *Hosts*.
2. Click *Import* in the top right corner.
3. Select the import file.
4. Click *Import* in the bottom right corner of the configuration form.

![](../../../assets/en/manual/xml_export_import/import_hosts.png){width="600"}

If you mark the *Advanced options* checkbox, a detailed list of all importable elements will be displayed - mark or unmark each import rule as required.

If you click the checkbox in the *All* row, all elements below it will be marked/unmarked.

Import rules:

|Rule|Description|
|----|-----------|
|*Update existing*|Existing elements will be updated using data from the import file. Otherwise, they will not be updated.|
|*Create new*|New elements will be created using data from the import file. Otherwise, they will not be created.|
|*Delete missing*|Existing elements not present in the import file will be removed. Otherwise, they will not be removed.<br>If *Delete missing* is marked for *Template linkage*, current template linkage not present in the import file will be unlinked. Entities (items, triggers, graphs, etc.) inherited from the unlinked templates will not be removed (unless the *Delete missing* option is selected for each entity as well).|

A success or failure message of the import will be displayed in the frontend.

[comment]: # ({/d8090da8-158cdcbf})

[comment]: # ({25e93578-93059e09})
#### Export format

Export format in YAML:

```yaml
zabbix_export:
  version: '7.0'
  host_groups:
    - uuid: f2481361f99448eea617b7b1d4765566
      name: 'Discovered hosts'
    - uuid: 6f6799aa69e844b4b3918f779f2abf08
      name: 'Zabbix servers'
  hosts:
    - host: 'Zabbix server 1'
      name: 'Main Zabbix server'
      monitored_by: 'SERVER'
      templates:
        - name: 'Linux by Zabbix agent'
        - name: 'Zabbix server health'
      groups:
        - name: 'Discovered hosts'
        - name: 'Zabbix servers'
      interfaces:
        - ip: 192.168.1.1
          interface_ref: if1
      items:
        - name: 'Zabbix trap'
          type: TRAP
          key: trap
          delay: '0'
          history: 1w
          preprocessing:
            - type: MULTIPLIER
              parameters:
                - '8'
          tags:
            - tag: component
              value: 'raw'
          triggers:
            - expression: 'last(/Zabbix server 1/trap)=0'
              name: 'Last value is zero'
              priority: WARNING
              tags:
                - tag: scope
                  value: 'availability'
      tags:
        - tag: service
          value: zabbix-server
      macros:
        - macro: '{$HOST.MACRO}'
          value: '123'
        - macro: '{$PASSWORD1}'
          type: SECRET_TEXT
      inventory:
        type: 'Zabbix server'
        name: yyyyyy-HP-Pro-3010-Small-Form-Factor-PC
        os: 'Linux yyyyyy-HP-Pro-3010-Small-Form-Factor-PC 4.4.0-165-generic #193-Ubuntu SMP Tue Sep 17 17:42:52 UTC 2019 x86_64'
      inventory_mode: AUTOMATIC
  graphs:
    - name: 'CPU utilization server'
      show_work_period: 'NO'
      show_triggers: 'NO'
      graph_items:
        - drawtype: FILLED_REGION
          color: FF5555
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,steal]'
        - sortorder: '1'
          drawtype: FILLED_REGION
          color: 55FF55
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,softirq]'
        - sortorder: '2'
          drawtype: FILLED_REGION
          color: '009999'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,interrupt]'
        - sortorder: '3'
          drawtype: FILLED_REGION
          color: '990099'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,nice]'
        - sortorder: '4'
          drawtype: FILLED_REGION
          color: '999900'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,iowait]'
        - sortorder: '5'
          drawtype: FILLED_REGION
          color: '990000'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,system]'
        - sortorder: '6'
          drawtype: FILLED_REGION
          color: '000099'
          calc_fnc: MIN
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,user]'
        - sortorder: '7'
          drawtype: FILLED_REGION
          color: '009900'
          item:
            host: 'Zabbix server 1'
            key: 'system.cpu.util[,idle]'

```

[comment]: # ({/25e93578-93059e09})

[comment]: # ({647dd50a-2c61d3f8})
## Exported elements

Exported elements are explained in the tables below.

|Element|<|Type|Description|
|-|---|---|-----------------------|
|version|<|string|(required) Zabbix version.|
|host_groups|<| |(required) Root element for host groups.|
|<|uuid|string|(required) Unique identifier for this host group.|
|^|name|string|(required) Host group name.|
|hosts|<| |Root element for [hosts](#hosts).|

[comment]: # ({/647dd50a-2c61d3f8})

[comment]: # ({0908afaa-eedfe2b9})
### Hosts

|Element|<|Type|Description|
|-|---|---|-----------------------|
|host|<|string|(required) Unique host name.|
|name|<|string|Visible host name.|
|description|<|text|Host description.|
|monitored_by|<|string|Host is monitored by: SERVER, PROXY, or PROXY_GROUP.|
|proxy|<| |Root element for proxy.|
| |name|string|(required) Name of the proxy (if any) that monitors the host.|
|proxy_group|<| |Root element for proxy group.|
| |name|string|(required) Name of the proxy group (if any) that is used to monitor the host.|
|status|<|string|Host status.<br>Possible values:^[1](#footnotes)^ ENABLED (0, default), DISABLED (1).|
|ipmi\_authtype|<|string|IPMI session authentication type.<br>Possible values:^[1](#footnotes)^ DEFAULT (-1, default), NONE (0), MD2 (1), MD5 (2), STRAIGHT (4), OEM (5), RMCP\_PLUS (6).|
|ipmi\_privilege|<|string|IPMI session privilege level.<br>Possible values:^[1](#footnotes)^ CALLBACK (1), USER (2, default), OPERATOR (3), ADMIN (4), OEM (5).|
|ipmi\_username|<|string|Username for IPMI checks.|
|ipmi\_password|<|string|Password for IPMI checks.|
|templates|<| |Root element for linked templates.|
| |name|string|(required) Template name.|
|groups|<| |Root element for host groups to which the host belongs.|
| |name|string|(required) Host group name.|
|interfaces|<| |Root element for [host interfaces](#host-interfaces).|
|items|<| |Root element for [host items](#host-items).|
|discovery_rules|<| |Root element for [host low-level discovery rules](#host-low-level-discovery-rules).|
|http_tests|<| |Root element for [host web scenarios](#host-web-scenarios).|
|tags|<| |Root element for host tags.|
|<|tag|string|(required) Tag name.|
|^|value|string|Tag value.|
|macros|<| |Root element for host macros.|
|<|macro|string|(required) User macro name.|
|^|type|string|User macro type.<br>Possible values:^[1](#footnotes)^ TEXT (0, default), SECRET\_TEXT (1), VAULT (2).|
|^|value|string|User macro value.|
|^|description|string|User macro description.|
|inventory|<| |Root element for host inventory.|
| |<inventory\_property>|string|Inventory property. All properties have their respective element (`type`, `name`, `os`, etc.; for example, see [Export format](#export-format)).|
|inventory\_mode|<|string|Inventory mode.<br>Possible values:^[1](#footnotes)^ DISABLED (-1), MANUAL (0, default), AUTOMATIC (1).|
|valuemaps|<| |Root element for [host value maps](#host-value-maps).|

::: noteclassic
See also: [Host object](/manual/api/reference/host/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/0908afaa-eedfe2b9})

[comment]: # ({5f212fe4-c8da7bba})
#### Host interfaces

|Element|<|Type|Description|
|-|---|---|-----------------------|
|default|<|string|Whether this is the primary host interface. Note that there can be only one primary interface of one type on a host.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|type|<|string|Interface type.<br>Possible values:^[1](#footnotes)^ ZABBIX (1, default), SNMP (2), IPMI (3), JMX (4).|
|useip|<|string|Whether to use IP as the interface for connecting to the host (otherwise, DNS will be used).<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|ip|<|string|(required for IP connections) IP address (IPv4 or IPv6).|
|dns|<|string|(required for DNS connections) DNS name.|
|port|<|string|Port number.|
|details|<| |Root element for interface details.|
|<|version|string|Use this SNMP version.<br>Possible values:^[1](#footnotes)^ SNMPV1 (1), SNMP\_V2C (2, default), SNMP\_V3 (3).|
|^|community|string|(required for SNMPv1 and SNMPv2 items) SNMP community.|
|^|max_repetitions|string|Max repetition value for native SNMP bulk requests (GetBulkRequest-PDUs).<br>Supported for SNMPv2 and SNMPv3 items (`discovery[]` and `walk[]` items).<br>Default: 10.|
|^|contextname|string|SNMPv3 context name.<br>Supported for SNMPv3 items.|
|^|securityname|string|SNMPv3 security name.<br>Supported for SNMPv3 items.|
|^|securitylevel|string|SNMPv3 security level.<br>Supported for SNMPv3 items.<br>Possible values:^[1](#footnotes)^ NOAUTHNOPRIV (0, default), AUTHNOPRIV (1), AUTHPRIV (2).|
|^|authprotocol|string|SNMPv3 authentication protocol.<br>Supported for SNMPv3 items.<br>Possible values:^[1](#footnotes)^ MD5 (0, default), SHA1 (1), SHA224 (2), SHA256 (3), SHA384 (4), SHA512 (5).|
|^|authpassphrase|string|SNMPv3 authentication passphrase.<br>Supported for SNMPv3 items.|
|^|privprotocol|string|SNMPv3 privacy protocol.<br>Supported for SNMPv3 items.<br>Possible values:^[1](#footnotes)^ DES (0, default), AES128 (1), AES192 (2), AES256 (3), AES192C (4), AES256C (5).|
|^|privpassphrase|string|SNMPv3 privacy passphrase.<br>Supported for SNMPv3 items.|
|^|bulk|string|Use bulk requests for SNMP.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|interface\_ref|<|string|Interface reference name to be used in items (format: `if<N>`).|

::: noteclassic
See also: [Host interface object](/manual/api/reference/hostinterface/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/5f212fe4-c8da7bba})

[comment]: # ({11a71dce-8a2e4e2f})
#### Host items

|Element|<|Type|Description|
|-|---|---|-----------------------|
|name|<|string|(required) Item name.|
|type|<|string|Item type.<br>Possible values:^[1](#footnotes)^ ZABBIX\_PASSIVE (0, default), TRAP (2), SIMPLE (3), INTERNAL (5), ZABBIX\_ACTIVE (7), EXTERNAL (10), ODBC (11), IPMI (12), SSH (13), TELNET (14), CALCULATED (15), JMX (16), SNMP\_TRAP (17), DEPENDENT (18), HTTP\_AGENT (19), SNMP\_AGENT (20), ITEM\_TYPE\_SCRIPT (21), ITEM\_TYPE\_BROWSER (22).|
|snmp\_oid|<|string|(required for SNMP\_AGENT items) SNMP object ID.|
|key|<|string|(required) Item key.|
|delay|<|string|Update interval of the item.<br>Default: 1m. The value will always be 0 for TRAP items.|
|history|<|string|Time period (using [time suffix](/manual/appendix/suffixes#time-suffixes), [user macro](/manual/config/macros/user_macros) or [LLD macro](/manual/config/macros/lld_macros)) of how long the history data should be stored.<br>Default: 31d.|
|trends|<|string|Time period (using [time suffix](/manual/appendix/suffixes#time-suffixes), [user macro](/manual/config/macros/user_macros) or [LLD macro](/manual/config/macros/lld_macros)) of how long the trends data should be stored.<br>Default: 365d.|
|status|<|string|Item status.<br>Possible values:^[1](#footnotes)^ ENABLED (0, default), DISABLED (1).|
|value\_type|<|string|Received value type.<br>Possible values:^[1](#footnotes)^ FLOAT (0), CHAR (1), LOG (2), UNSIGNED (3, default), TEXT (4), BINARY (5).|
|allowed\_hosts|<|string|List of comma-delimited IP addresses of hosts allowed to send data for the item.<br>Supported for TRAP and HTTP\_AGENT items.|
|units|<|string|Received value units (bps, B, etc.).|
|params|<|text|Additional parameters depending on the type of the item (executed script for SSH and TELNET items; SQL query for ODBC items; formula for CALCULATED items; the script for ITEM\_TYPE\_SCRIPT and ITEM\_TYPE\_BROWSER items).|
|ipmi\_sensor|<|string|IPMI sensor.<br>Supported for IPMI items.|
|authtype|<|string|Authentication type.<br>Supported for SSH and HTTP\_AGENT items.<br>Possible values for SSH items:^[1](#footnotes)^ PASSWORD (0, default), PUBLIC\_KEY (1).<br>Possible values for HTTP\_AGENT items:^[1](#footnotes)^ NONE (0, default), BASIC (1), NTLM (2), Kerberos (3), or Digest (4).|
|username|<|string|(required for SSH and TELNET items) Username for authentication.<br>Supported for SIMPLE, ODBC, JMX and HTTP\_AGENT items.<br>When used for JMX items, `password` (see below) should also be specified or both elements should be left blank.|
|password|<|string|(required for SSH and TELNET items) Password for authentication.<br>Supported for SIMPLE, ODBC, JMX and HTTP\_AGENT items.<br>When used for JMX items, `username` (see above) should also be specified or both elements should be left blank.|
|publickey|<|string|(required for SSH items) Name of the public key file.|
|privatekey|<|string|(required for SSH items) Name of the private key file.|
|description|<|text|Item description.|
|inventory\_link|<|string|Host inventory field that is populated by the item.<br>Possible values:^[1](#footnotes)^ NONE (0), ALIAS (4), etc. (see [Host inventory](/manual/api/reference/host/object#host-inventory) for supported fields).|
|valuemap|<| |Root element for item value maps.|
| |name|string|(required) Name of the value map to use for the item.|
|logtimefmt|<|string|Format of the time in log entries.<br>Supported for items of LOG value type.|
|preprocessing|<| |Root element for item value preprocessing.|
| |step| |Root element for [host item value preprocessing steps](#host-item-value-preprocessing-steps).|
|interface\_ref|<|string|Reference to the host interface (format: `if<N>`).|
|jmx\_endpoint|<|string|JMX endpoint.<br>Supported for JMX items.|
|master_item|<| |(required for DEPENDENT items) Root element for dependent item's master item.|
| |key|string|(required) Dependent item's master item key.|
|timeout|<|string|Item data polling request timeout.<br>Supported for the [Timeouts](/manual/web_interface/frontend_sections/administration/general#timeouts) list of item types.|
|url|<|string|(required for HTTP\_AGENT items) URL string.|
|query_fields|<| |Root element for query parameters.<br>Supported for HTTP\_AGENT items.|
|<|name|string|(required for HTTP\_AGENT items) Query parameter name.|
|^|value|string|Query parameter value.<br>Supported for HTTP\_AGENT items.|
|parameters|<| |Root element for user-defined parameters.<br>Supported for ITEM\_TYPE\_SCRIPT and ITEM\_TYPE\_BROWSER items.|
|<|name|string|(required for ITEM\_TYPE\_SCRIPT and ITEM\_TYPE\_BROWSER items) User-defined parameter name.|
|^|value|string|User-defined parameter value.<br>Supported for ITEM\_TYPE\_SCRIPT and ITEM\_TYPE\_BROWSER items.|
|posts|<|string|HTTP(S) request body data.<br>Supported for HTTP\_AGENT items.|
|status\_codes|<|string|Ranges of required HTTP status codes, separated by commas.<br>Supported for HTTP\_AGENT items.|
|follow\_redirects|<|string|Follow response redirects while polling data.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|post\_type|<|string|Type of post data body.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ RAW (0, default), JSON (2), XML (3).|
|http\_proxy|<|string|HTTP(S) proxy connection string.<br>Supported for HTTP\_AGENT items.|
|headers|<| |Root element for HTTP(S) request headers.<br>Supported for HTTP\_AGENT items.|
|<|name|string|(required for HTTP\_AGENT items) Header name.|
|^|value|string|(required for HTTP\_AGENT items) Header value.|
|retrieve\_mode|<|string|What part of response should be stored.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ BODY (0, default), HEADERS (1), BOTH (2).|
|request\_method|<|string|Request method type.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ GET (0, default), POST (1), PUT (2), HEAD (3).|
|output\_format|<|string|How to process response.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ RAW (0, default), JSON (1).|
|allow\_traps|<|string|Allow to populate value similarly to the trapper item.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|ssl\_cert\_file|<|string|Public SSL Key file path.<br>Supported for HTTP\_AGENT items.|
|ssl\_key\_file|<|string|Private SSL Key file path.<br>Supported for HTTP\_AGENT items.|
|ssl\_key\_password|<|string|Password for SSL Key file.<br>Supported for HTTP\_AGENT items.|
|verify\_peer|<|string|Whether to validate that the host's certificate is authentic.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|verify\_host|<|string|Whether to validate that the host name for the connection matches the one in the host's certificate.<br>Supported for HTTP\_AGENT items.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|tags|<| |Root element for item tags.|
|<|tag|string|(required) Tag name.|
|^|value|string|Tag value.|
|triggers|<| |Root element for [host item triggers](#host-item-triggers).|

::: noteclassic
See also: [Item object](/manual/api/reference/item/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/11a71dce-8a2e4e2f})

[comment]: # ({4928b4c6-f0f3fd08})
##### Host item value preprocessing steps

|Element|<|Type|Description|
|-|---|---|-----------------------|
|type|<|string|(required) The item value preprocessing step type.<br>Possible values:^[1](#footnotes)^ MULTIPLIER (1), RTRIM (2), LTRIM (3), TRIM (4), REGEX (5), BOOL\_TO\_DECIMAL (6), OCTAL\_TO\_DECIMAL (7), HEX\_TO\_DECIMAL (8), SIMPLE\_CHANGE (9, calculated: received value - previous value), CHANGE\_PER\_SECOND (10, calculated: (received value - previous value)/(time now - time of last check)), XMLPATH (11), JSONPATH (12), IN\_RANGE (13), MATCHES\_REGEX (14), NOT\_MATCHES\_REGEX (15), CHECK\_JSON\_ERROR (16), CHECK\_XML\_ERROR (17), CHECK\_REGEX\_ERROR (18), DISCARD\_UNCHANGED (19), DISCARD\_UNCHANGED\_HEARTBEAT (20), JAVASCRIPT (21), PROMETHEUS\_PATTERN (22), PROMETHEUS\_TO\_JSON (23), CSV\_TO\_JSON (24), STR\_REPLACE (25), CHECK\_NOT\_SUPPORTED (26), XML\_TO\_JSON (27), SNMP\_WALK\_VALUE (28), SNMP\_WALK\_TO\_JSON (29), SNMP\_GET\_VALUE (30).|
|parameters|<| |(required) Root element for parameters of the item value preprocessing step.|
| |parameter|string|Individual parameter of the item value preprocessing step.|
|error\_handler|<|string|Action type used in case of preprocessing step failure.<br>Possible values:^[1](#footnotes)^ ORIGINAL\_ERROR (0, default), DISCARD\_VALUE (1), CUSTOM\_VALUE (2), CUSTOM\_ERROR (3).|
|error\_handler\_params|<|string|Error handler parameters.|

::: noteclassic
See also: [Item preprocessing object](/manual/api/reference/item/object#item-preprocessing) (refer to the relevant property with a matching name).
:::

[comment]: # ({/4928b4c6-f0f3fd08})

[comment]: # ({6fddf74c-5ff5f79a})
##### Host item triggers

|Element|<|Type|Description|
|-|---|---|-----------------------|
|uuid|<|string|(required) Unique identifier for this trigger.|
|expression|<|string|(required) Trigger expression.|
|recovery\_mode|<|string|Basis for generating OK events.<br>Possible values:^[1](#footnotes)^ EXPRESSION (0, default), RECOVERY\_EXPRESSION (1), NONE (2).|
|recovery\_expression|<|string|Trigger recovery expression.|
|correlation\_mode|<|string|Correlation mode (no event correlation or event correlation by tag).<br>Possible values:^[1](#footnotes)^ DISABLED (0, default), TAG\_VALUE (1).|
|correlation\_tag|<|string|The tag name to be used for event correlation.|
|name|<|string|(required) Trigger name.|
|event\_name|<|string|Event name.|
|opdata|<|string|Operational data.|
|url\_name|<|string|Label for the URL associated with the trigger.|
|url|<|string|URL associated with the trigger.|
|status|<|string|Trigger status.<br>Possible values:^[1](#footnotes)^ ENABLED (0, default), DISABLED (1).|
|priority|<|string|Trigger severity.<br>Possible values:^[1](#footnotes)^ NOT\_CLASSIFIED (0, default), INFO (1), WARNING (2), AVERAGE (3), HIGH (4), DISASTER (5).|
|description|<|text|Trigger description.|
|type|<|string|Event generation type (single problem event or multiple problem events).<br>Possible values:^[1](#footnotes)^ SINGLE (0, default), MULTIPLE (1).|
|manual\_close|<|string|Manual closing of problem events.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|dependencies|<| |Root element for dependencies.|
|<|name|string|(required) Dependency trigger name.|
|^|expression|string|(required) Dependency trigger expression.|
|^|recovery\_expression|string|Dependency trigger recovery expression.|
|tags|<| |Root element for trigger tags.|
|<|tag|string|(required) Tag name.|
|^|value|string|Tag value.|

::: noteclassic
See also: [Trigger object](/manual/api/reference/trigger/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/6fddf74c-5ff5f79a})

[comment]: # ({df622d27-19e8eae6})
#### Host low-level discovery rules

::: noteimportant
Most host low-level discovery rule elements are the same as for [host items](#host-items).
The table below describes those elements that differ from host items.
:::

|Element|<|Type|Description|
|-|---|---|-----------------------|
|type|<|string|Item type.<br>Possible values:^[1](#footnotes)^ ZABBIX\_PASSIVE (0, default), TRAP (2), SIMPLE (3), INTERNAL (5), ZABBIX\_ACTIVE (7), EXTERNAL (10), ODBC (11), IPMI (12), SSH (13), TELNET (14), JMX (16), DEPENDENT (18), HTTP\_AGENT (19), SNMP\_AGENT (20), ITEM\_TYPE\_SCRIPT (21), ITEM\_TYPE\_BROWSER (22).|
|key|<|string|(required) The low-level discovery rule key.|
|filter|<| |Root element for [host low-level discovery rule filters](#host-low-level-discovery-rule-filters).|
|lifetime|<|string|Time period (using seconds, [time suffix](/manual/appendix/suffixes#time-suffixes), or [user macro](/manual/config/macros/user_macros)), after which no longer discovered resources will be deleted.<br>Default: 7d.|
|lifetime_type|<|string|Scenario for deleting lost LLD resources.<br>Possible values: DELETE\_NEVER, DELETE\_IMMEDIATELY, DELETE\_AFTER.|
|enabled_lifetime|<|string|Time period (using seconds, [time suffix](/manual/appendix/suffixes#time-suffixes), or [user macro](/manual/config/macros/user_macros)), after which no longer discovered resources will be disabled.|
|enabled_lifetime_type|<|string|Scenario for disabling lost LLD resources.<br>Possible values: DISABLE\_NEVER, DISABLE\_IMMEDIATELY, DISABLE\_AFTER.|
|item\_prototypes|<| |Root element for host item prototype elements, which are the same as for [host items](#host-items).|
|trigger\_prototypes|<| |Root element for host trigger prototype elements, which are the same as for [host item triggers](#host-item-triggers).|
|graph\_prototypes|<| |Root element for host graph prototypes, which are the same as for [host graphs](#host-graphs).|
|host\_prototypes|<| |Root element for host prototypes, which are the same as for [hosts](#hosts).|
|master_item|<|string|(required for DEPENDENT rules) Root element for the dependent rule's master item.|
|lld\_macro\_paths|<| |Root element for low-level discovery rule macro paths.|
|<|lld\_macro|string|(required) Low-level discovery rule macro name.|
|^|path|string|(required) Selector for value, which will be assigned to the corresponding macro.|
|preprocessing|<| |Root element for low-level discovery rule value preprocessing.|
| |step| |Root element for low-level discovery rule value preprocessing step elements, which are the same as for [host item value preprocessing steps](#host-item-preprocessing-steps), except with fewer possible values. See also: [LLD rule preprocessing object](/manual/api/reference/discoveryrule/object#lld-rule-preprocessing).|
|overrides|<| |Root element for low-level discovery rule override rules.|
|<|name|string|(required) Unique override name.|
|^|step|string|(required) Unique order number of the override.|
|^|stop|string|Stop processing next overrides if matches.|
|^|filter| |Root element for low-level discovery rule override rule filter elements, which are the same as for [host low-level discovery rule filters](#host-low-level-discovery-rule-filters).|
|^|operations| |Root element for [host low-level discovery rule override operations](#host-low-level-discovery-rule-override-operations).|

::: noteclassic
See also: [LLD rule object](/manual/api/reference/discoveryrule/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/df622d27-19e8eae6})

[comment]: # ({0d030aaa-a75b2d66})
##### Host low-level discovery rule filters

|Element|<|Type|Description|
|-|---|---|-----------------------|
|evaltype|<|string|Override filter condition evaluation method.<br>Possible values:^[1](#footnotes)^ AND\_OR (0, default), AND (1), OR (2), FORMULA (3).|
|formula|<|string|Custom calculation formula for filter conditions.|
|conditions|<| |Root element for filter conditions.|
|<|macro|string|(required) The name of the low-level discovery macro to perform the check on.|
|^|value|string|Value to compare with.|
|^|operator|string|Condition operator.<br>Possible values:^[1](#footnotes)^ MATCHES\_REGEX (8, default), NOT\_MATCHES\_REGEX (9).|
|^|formulaid|string|(required) Arbitrary unique ID that is used to reference a condition from the custom expression. Can only contain capital-case letters. The ID must be defined by the user when modifying filter conditions, but will be generated anew when requesting them afterward.|

::: noteclassic
See also: [LLD rule filter object](/manual/api/reference/discoveryrule/object#lld-rule-filter) (refer to the relevant property with a matching name).
:::

[comment]: # ({/0d030aaa-a75b2d66})

[comment]: # ({f62c5cea-77148deb})
##### Host low-level discovery rule override operations

|Element|<|Type|Description|
|-|---|---|-----------------------|
|operationobject|<|string|Object to which the operation is applied.<br>Possible values:^[1](#footnotes)^ ITEM_PROTOTYPE (0), TRIGGER_PROTOTYPE (1), GRAPH_PROTOTYPE (2), HOST_PROTOTYPE (3).|
|operator|<|string|Override condition operator.<br>Possible values:^[1](#footnotes)^ EQUAL (1), NOT_EQUAL (2), LIKE (3), NOT_LIKE (4), REGEXP (5), NOT_REGEXP (6).|
|value|<|string|A regular expression or a string for the override condition operator.|
|status|<|string|Status of the object upon the override operation.|
|discover|<|string|Whether the object is added as a result of the discovery.|
|delay|<|string|Update interval set for the item prototype upon the override operation.|
|history|<|string|History storage period set for the item prototype upon the override operation.|
|trends|<|string|Trend storage period set for the item prototype upon the override operation.|
|severity|<|string|Trigger prototype severity set upon the override operation.|
|tags|<| |Root element for the tags set for the object upon the override operation.|
|<|tag|string|(required) Tag name.|
|^|value|string|Tag value.|
|templates|<| |Root element for the templates linked to the host prototype upon the override operation.|
| |name|string|(required) Template name.|
|inventory_mode|<|string|Host prototype inventory mode set upon the override operation.|

::: noteclassic
See also: [LLD rule override operation object](/manual/api/reference/discoveryrule/object#lld-rule-override-operation) (refer to the relevant property with a matching name).
:::

[comment]: # ({/f62c5cea-77148deb})

[comment]: # ({776aa762-cae5eb15})
#### Host web scenarios

|Element|<|Type|Description|
|-|---|---|-----------------------|
|uuid|<|string|(required) Unique identifier for this web scenario.|
|name|<|string|(required) Web scenario name.|
|delay|<|string|Frequency (using seconds, [time suffix](/manual/appendix/suffixes#time-suffixes), or [user macro](/manual/config/macros/user_macros)) of executing web scenario.<br>Default: 1m.|
|attempts|<|integer|The number of attempts for executing web scenario steps.<br>Possible values: 1-10 (default: 1).|
|agent|<|string|Client agent. Zabbix will pretend to be the selected browser.<br>This is useful when a website returns different content for different browsers.<br>Default: Zabbix.|
|http\_proxy|<|string|Proxy that will be used by the web scenario given as: `http://[username[:password]@]proxy.example.com[:port]`|
|variables|<| |Root element for web scenario variables that may be used in scenario steps.|
|<|name|string|(required) Variable name.|
|^|value|text|(required) Variable value.|
|headers|<| |Root element for HTTP headers to be sent when performing a request.<br>Headers should be listed using the same syntax as they would appear in the HTTP protocol.|
|<|name|string|(required) Header name.|
|^|value|text|(required) Header value.|
|status|<|string|Web scenario status.<br>Possible values:^[1](#footnotes)^ ENABLED (0, default), DISABLED (1).|
|authentication|<|string|Authentication method.<br>Possible values:^[1](#footnotes)^ NONE (0, default), BASIC (1), NTLM (2), Kerberos (3), or Digest (4).|
|http\_user|<|string|User name used for BASIC (HTTP), NTLM, Kerberos, or Digest authentication.|
|http\_password|<|string|Password used for BASIC (HTTP), NTLM, Kerberos, or Digest authentication.|
|verify\_peer|<|string|Verify the SSL certificate of the web server.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|verify\_host|<|string|Verify that the *Common Name* field or the *Subject Alternate Name* field of the web server certificate matches.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|ssl\_cert\_file|<|string|Name of the SSL certificate file used for client authentication (must be in PEM format).|
|ssl\_key\_file|<|string|Name of the SSL private key file used for client authentication (must be in PEM format).|
|ssl\_key\_password|<|string|SSL private key file password.|
|steps|<| |(required) Root element for [host web scenario steps](#host-web-scenario-steps).|
|tags|<| |Root element for web scenario tags.|
|<|tag|string|(required) Tag name.|
|^|value|string|Tag value.|

::: noteclassic
See also: [Web scenario object](/manual/api/reference/httptest/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/776aa762-cae5eb15})

[comment]: # ({2818e5c8-3645afb3})
##### Host web scenario steps

|Element|<|Type|Description|
|-|---|---|-----------------------|
|name|<|string|(required) Web scenario step name.|
|url|<|string|(required) URL for monitoring.|
|query\_fields|<| |Root element for query parameters (an array of HTTP fields to be added to the URL when performing a request).|
|<|name|string|(required) Query parameter name.|
|^|value|string|Query parameter value.|
|posts|<| |Root element for HTTP POST variables (a string (raw post data) or an array of HTTP fields (form field data)).|
|<|name|string|(required) Post field name.|
|^|value|string|(required) Post field value.|
|variables|<| |Root element of step-level variables (macros) that should be applied after this step.<br>If the variable value has a 'regex:' prefix, then its value is extracted from the data returned by this step according to the regular expression pattern following the 'regex:' prefix|
|<|name|string|(required) Variable name.|
|^|value|text|(required) Variable value.|
|headers|<| |Root element for HTTP headers to be sent when performing a request.|
|<|name|string|(required) Header name.|
|^|value|text|(required) Header value.|
|follow\_redirects|<|string|Follow HTTP redirects.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|retrieve\_mode|<|string|HTTP response retrieve mode.<br>Possible values:^[1](#footnotes)^ BODY (0, default), HEADERS (1), BOTH (2).|
|timeout|<|string|Timeout (using seconds, [time suffix](/manual/appendix/suffixes#time-suffixes), or [user macro](/manual/config/macros/user_macros)) of step execution.<br>Default: 15s.|
|required|<|string|Text that must be present in the response (ignored if empty).|
|status\_codes|<|string|A comma-delimited list of accepted HTTP status codes (e.g., `200-201,210-299`; ignored if empty).|

::: noteclassic
See also: [Web scenario step object](/manual/api/reference/httptest/object#scenario-step) (refer to the relevant property with a matching name).
:::

[comment]: # ({/2818e5c8-3645afb3})

[comment]: # ({eefa7133-0a8a430a})
#### Host graphs

|Element|<|Type|Description|
|-|---|---|-----------------------|
|uuid|<|string|Unique identifier of the graph.|
|name|<|string|(required) Graph name.|
|width|<|integer|Graph width, in pixels.<br>Used for preview and for pie/exploded graphs.<br>Possible values:^[1](#footnotes)^ 20-65535 (default: 900).|
|height|<|integer|Graph height, in pixels.<br>Used for preview and for pie/exploded graphs.<br>Possible values:^[1](#footnotes)^ 20-65535 (default: 900).|
|yaxismin|<|double|Value of Y axis minimum.<br>Supported for FIXED minimum value of Y axis.<br>Default: 0.|
|yaxismax|<|double|Value of Y axis maximum.<br>Supported for FIXED minimum value of X axis.<br>Default: 0.|
|show\_work\_period|<|string|Highlight non-working hours.<br>Supported for NORMAL and STACKED graphs.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|show\_triggers|<|string|Display simple trigger values as a line.<br>Supported for NORMAL and STACKED graphs.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|type|<|string|Graph type.<br>Possible values:^[1](#footnotes)^ NORMAL (0, default), STACKED (1), PIE (2), EXPLODED (3).|
|show\_legend|<|string|Display graph legend.<br>Possible values:^[1](#footnotes)^ NO (0), YES (1, default).|
|show\_3d|<|string|Enable 3D style.<br>Supported for NORMAL and STACKED graphs.<br>Possible values:^[1](#footnotes)^ NO (0, default), YES (1).|
|percent\_left|<|double|Show the percentile line for left axis.<br>Supported for NORMAL graphs.<br>Default: 0.|
|percent\_right|<|double|Show the percentile line for right axis.<br>Supported for NORMAL graphs.<br>Default: 0.|
|ymin\_type\_1|<|string|Minimum value of Y axis.<br>Supported for NORMAL and STACKED graphs.<br>Possible values:^[1](#footnotes)^ CALCULATED (0, default), FIXED (1), ITEM (2).|
|ymin\_item\_1|<| |(required if `ymin_type_1` is set to `ITEM`) Root element for individual item details.|
|<|host|string|(required) Item host.|
|^|key|string|(required) Item key.|
|ymax\_type\_1|<|string|Maximum value of Y axis.<br>Supported for NORMAL and STACKED graphs.<br>Possible values:^[1](#footnotes)^ CALCULATED (0, default), FIXED (1), ITEM (2).|
|ymax\_item\_1|<| |(required if `ymax_type_1` is set to `ITEM`) Root element for individual item details.|
|<|host|string|(required) Item host.|
|^|key|string|(required) Item key.|
|graph\_items|<| |(required) Root element for [host graph items](#host-graph-items).|

::: noteclassic
See also: [Graph object](/manual/api/reference/graph/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/eefa7133-0a8a430a})

[comment]: # ({7b0dd7dd-21ce205d})
##### Host graph items

|Element|<|Type|Description|
|-|---|---|-----------------------|
|sortorder|<|integer|Draw order. The smaller value is drawn first. Can be used to draw lines or regions behind (or in front of) another.|
|drawtype|<|string|Draw style of the graph item.<br>Supported for NORMAL graphs.<br>Possible values:^[1](#footnotes)^ SINGLE\_LINE (0, default), FILLED\_REGION (1), BOLD\_LINE (2), DOTTED\_LINE (3), DASHED\_LINE (4), GRADIENT\_LINE (5).|
|color|<|string|Element color (6 symbols, hex).|
|yaxisside|<|string|Side of the graph where the graph item's Y scale will be drawn.<br>Supported for NORMAL and STACKED graphs.|<br>Possible values:^[1](#footnotes)^ LEFT (0, default), RIGHT (1).|
|calc\_fnc|<|string|Data to draw if more than one value exists for an item.<br>Possible values:^[1](#footnotes)^ MIN (1), AVG (2, default), MAX (4), ALL (7; minimum, average, and maximum; supported for simple graphs), LAST (9, supported for pie/exploded graphs).|
|type|<|string|Graph item type.<br>Possible values:^[1](#footnotes)^ SIMPLE (0, default), GRAPH\_SUM (2; value of the item represents the whole pie; supported for pie/exploded graphs).|
|item|<| |(required) Individual item.|
|<|host|string|(required) Item host.|
|^|key|string|(required) Item key.|

::: noteclassic
See also: [Graph item object](/manual/api/reference/graphitem/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/7b0dd7dd-21ce205d})

[comment]: # ({33208c4a-216805df})
#### Host value maps

|Element|<|Type|Description|
|-|---|---|-----------------------|
|uuid|<|string|(required) Unique identifier for this value map.|
|name|<|string|(required) Value map name.|
|mapping|<| |Root element for mappings.|
|<|type|string|Mapping match type.<br>Possible values:^[1](#footnotes)^ EQUAL (0, default), GREATER_OR_EQUAL (2), LESS_OR_EQUAL (3), IN_RANGE (4), REGEXP (5), DEFAULT (6).|
|^|value|string|Original value.|
|^|newvalue|string|(required) Value to which the original value is mapped to.|

::: noteclassic
See also: [Value map object](/manual/api/reference/valuemap/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/33208c4a-216805df})

[comment]: # ({8a9ebde1-869bd76e})
## Footnotes

^1^ API integer values in brackets, for example, ENABLED (0), are mentioned only for reference.
For more information, see the linked API object page in the table entry or at the end of each section.

[comment]: # ({/8a9ebde1-869bd76e})
