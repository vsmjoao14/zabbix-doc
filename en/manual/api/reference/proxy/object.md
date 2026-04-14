[comment]: # aside:1

[comment]: # ({7bc64dbb-7b0425dd})
# Proxy object

The following objects are directly related to the `proxy` API.

[comment]: # ({/7bc64dbb-7b0425dd})

[comment]: # ({f5bfc5ed-52ccb0be})
### Proxy

The proxy object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|proxyid|ID|ID of the proxy.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*<br>- *required* for update operations|
|name|string|Name of the proxy.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|
|proxy_groupid|ID|ID of the proxy group.<br><br>0 - proxy is not assigned to any proxy group.|
|local_address|string|Address for active agents. IP address or DNS name to connect to.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `proxy_groupid` is not `0`|
|local_port|string|Local proxy port number to connect to.<br><br>User macros are supported.<br><br>Default: 10051.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `proxy_groupid` is not `0`|
|operating_mode|integer|Type of proxy.<br><br>Possible values:<br>0 - active proxy;<br>1 - passive proxy.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|
|description|text|Description of the proxy.|
|lastaccess|timestamp|Time when the proxy last connected to the server.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*|
|address|string|IP address or DNS name to connect to.<br><br>User macros are supported.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if the Zabbix proxy operating mode is passive|
|port|string|Port number to connect to.<br><br>User macros are supported.<br><br>Default: 10051.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if the Zabbix proxy operating mode is passive|
|allowed_addresses|string|Comma-delimited IP addresses or DNS names of active Zabbix proxy.|
|tls\_connect|integer|Connections to host.<br><br>Possible values:<br>1 - *(default)* No encryption;<br>2 - PSK;<br>4 - certificate.|
|tls\_accept|integer|Connections from host.<br><br>Possible bitmap values:<br>1 - *(default)* No encryption;<br>2 - PSK;<br>4 - certificate.<br><br>This is a bitmask field; any sum of possible bitmap values is acceptable (for example, 6 for PSK and certificate).|
|tls\_issuer|string|Certificate issuer.|
|tls\_subject|string|Certificate subject.|
|tls\_psk\_identity|string|PSK identity; must be paired with only one PSK (across [autoregistration](/manual/api/reference/autoregistration/object), [hosts](/manual/api/reference/host/object), and [proxies](/manual/api/reference/proxy/object)).<br><br>Do not include sensitive information in the PSK identity, as it is sent unencrypted over the network to inform the receiver which PSK to use.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *write-only*<br>- *required* if `tls_connect` is set to "PSK", or `tls_accept` contains the "PSK" bit|
|tls\_psk|string|Pre-shared key (PSK); must be at least 32 hex digits.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *write-only*<br>- *required* if `tls_connect` is set to "PSK", or `tls_accept` contains the "PSK" bit|
|custom\_timeouts|integer|Whether to override global item timeouts on the proxy level.<br><br>Possible values:<br>0 - *(default)* use global settings;<br>1 - override timeouts.|
|timeout\_zabbix\_agent|string|Spend no more than `timeout_*` seconds on processing.<br>Accepts seconds or time unit with suffix (e.g., 30s, 1m). Also accepts user macros.<br><br>Possible values range: 1-600s.<br><br>Default: "".<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `custom_timeouts` is set to `1`.|
|timeout\_simple\_check|^|^|
|timeout\_snmp\_agent|^|^|
|timeout\_external\_check|^|^|
|timeout\_db\_monitor|^|^|
|timeout\_http\_agent|^|^|
|timeout\_ssh\_agent|^|^|
|timeout\_telnet\_agent|^|^|
|timeout\_script|^|^|
|timeout\_browser|^|^|
|version|integer|Version of proxy.<br><br>Three-part Zabbix version number, where two decimal digits are used for each part, e.g., 60401 for version 6.4.1, 70002 for version 7.0.2, etc.<br>0 - Unknown proxy version.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*|
|compatibility|integer|Version of proxy compared to Zabbix server version.<br><br>Possible values:<br>0 - Undefined;<br>1 - Current version (proxy and server have the same major version);<br>2 - Outdated version (proxy version is older than server version, but is partially supported);<br>3 - Unsupported version (proxy version is older than server previous LTS release version or server major version is older than proxy major version).<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*|
|state|integer|State of the proxy.<br><br>Possible values:<br>0 - Unknown;<br>1 - Offline;<br>2 - Online.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*|

[comment]: # ({/f5bfc5ed-52ccb0be})
