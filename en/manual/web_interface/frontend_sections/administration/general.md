[comment]: # ({fa0262ff-fa0262ff})
# 1 General

[comment]: # ({/fa0262ff-fa0262ff})

[comment]: # ({f36c2788-f36c2788})
#### Overview

The *Administration → General* section contains a number of subsections
for setting frontend-related defaults and customizing Zabbix.

The list of available subsections appears upon pressing on *General* in
the *Administration* menu section. It is also possible to switch between
subsections by using the title dropdown in the top left corner.

[comment]: # ({/f36c2788-f36c2788})

[comment]: # ({f2b61e57-4513c0d7})
#### GUI

This section provides customization of several frontend-related
defaults.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_gui.png)

Configuration parameters:

|Parameter|Description|
|--|--------|
|*Default language*|Default language for users who have not specified a language in their profiles and guest users.<br>For more information, see [Installation of additional frontend languages](/manual/appendix/install/locales).|
|*Default time zone*|Default [time zone](/manual/web_interface/time_zone#overview) for users who have not specified a time zone in their profiles and guest users.|
|*Default theme*|Default theme for users who have not specified a theme in their profiles and guest users.|
|*Limit for search and filter results*|Maximum amount of elements (rows) that will be displayed in a web-interface list, for example, in *Data collection > Hosts*.<br>*Note*: If set to, for example, '50', only the first 50 elements will be displayed in all affected frontend lists. If some list contains more than fifty elements, the indication of that will be the '+' sign in *"Displaying 1 to 50 of **50+** found"*. Also, if filtering is used and still there are more than 50 matches, only the first 50 will be displayed.<br>Note that increasing the value of this parameter may lead to decreased performance and increased memory consumption on the web server side.|
|*Max number of columns<br>and rows in overview tables*|Maximum number of columns and rows to display in Data overview and Trigger overview dashboard widgets. The same limit applies to both columns and rows. If more rows and/or columns than shown exist, the system will display a warning at the bottom of the table: "Not all results are displayed. Please provide more specific search criteria."|
|*Max count of elements<br>to show inside table cell*|For entries that are displayed in a single table cell, no more than configured here will be shown.|
|*Show warning if Zabbix server is down*|This parameter enables a warning message to be displayed in a browser window if the Zabbix server cannot be reached (possibly down). The message remains visible even if the user scrolls down the page. When hovered over, the message is temporarily hidden to reveal the contents underneath it.|
|*Working time*|This system-wide parameter defines working hours. In graphs, working time is displayed as a white background and non-working time is displayed as gray.<br>See [Time period specification](/manual/appendix/time_period) page for description of the time format.<br>[User macros](/manual/config/macros/user_macros) are supported.|
|*Show technical errors*|If checked, all registered users will be able to see technical errors (PHP/SQL). If unchecked, the information is only available to [Zabbix Super Admins](/manual/web_interface/frontend_sections/users/user_list#users-1) and users belonging to the user groups with enabled [debug mode](/manual/web_interface/debug_mode).|
|*Max history display period*|Maximum time period for which to display historical data in *Monitoring > Latest data*, host [web scenario](/manual/web_interface/frontend_sections/monitoring/hosts/web) information in *Monitoring > Hosts*, and in the *Data overview* dashboard widget.<br>Allowed range: 24 hours (default) - 1 week. [Time suffixes](/manual/appendix/suffixes), e.g. 1w (one week), 36h (36 hours), are supported.|
|*Time filter default period*|Time period to be used in graphs and dashboards by default. Allowed range: 1 minute - 10 years (default: 1 hour).<br>[Time suffixes](/manual/appendix/suffixes), e.g. 10m (ten minutes), 5w (five weeks), are supported.<br>Note: when a user changes the time period while viewing a graph, this time period is stored as user preference, replacing the global default or a previous user selection.|
|*Max period for time selector*|Maximum available time period for graphs and dashboards. Users will not be able to visualize older data. Allowed range: 1 year - 10 years (default: 2 years).<br>[Time suffixes](/manual/appendix/suffixes), e.g. 1y (one year), 365w (365 weeks), are supported.|

[comment]: # ({/f2b61e57-4513c0d7})

[comment]: # ({2e989d1e-2cf4d492})
#### Autoregistration

In this section, you can configure the encryption level for active agent
autoregistration.

![adm\_autoreg2.png](../../../../../assets/en/manual/web_interface/frontend_sections/administration/adm_autoreg2.png)

Parameters marked with an asterisk are mandatory.

Configuration parameters:

|Parameter|Description|
|--|--------|
|*Encryption level*|Select one or both options for encryption level:<br>**No encryption** - unencrypted connections are allowed<br>**PSK** - TLS encrypted connections with a pre-shared key are allowed|
|*PSK identity*|Enter the pre-shared key identity string.<br>This field is only available if 'PSK' is selected as *Encryption level*.<br>Do not put sensitive information in the PSK identity, it is transmitted unencrypted over the network to inform a receiver which PSK to use.|
|*PSK*|Enter the pre-shared key (an even number of hexadecimal characters).<br>Maximum length: 512 hex-digits (256-byte PSK) if Zabbix uses GnuTLS or OpenSSL library, 64 hex-digits (32-byte PSK) if Zabbix uses mbed TLS (PolarSSL) library.<br>Example: 1f87b595725ac58dd977beef14b97461a7c1045b9a1c963065002c5473194952<br>This field is only available if 'PSK' is selected as *Encryption level*.|

See also: [Secure
autoregistration](/manual/discovery/auto_registration#secure_autoregistration)

[comment]: # ({/2e989d1e-2cf4d492})

[comment]: # ({5a2ce09b-5efe6051})
#### Timeouts

In this section, it is possible to set global item-type timeouts and network timeouts.
All fields in this form are mandatory.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/global_timeout.png)

|Parameter|<|Description|
|-|-|--------|
|*Timeouts for item types*|<|How many seconds to wait for a response from a monitored item (based on its type).<br>Allowed range: 1 - 600s (default: 3s; default for [Browser](/manual/config/items/itemtypes/browser) item type: 60s).<br>[Time suffixes](/manual/appendix/suffixes#time-suffixes), e.g. 30s, 1m, and [user macros](/manual/config/macros/user_macros) are supported.<br><br>Supported item types:<br>- [Zabbix agent](/manual/config/items/itemtypes/zabbix_agent) (both passive and active checks)<br>- [Simple check](/manual/config/items/itemtypes/simple_checks) (except `icmpping*`, `vmware.*` items)<br>- [SNMP agent](/manual/config/items/itemtypes/snmp) (only for SNMP `walk[OID]` and `get[OID]` items)<br>- [External check](/manual/config/items/itemtypes/external)<br>- [Database monitor](/manual/config/items/itemtypes/odbc_checks)<br>- [HTTP agent](/manual/config/items/itemtypes/http)<br>- [SSH agent](/manual/config/items/itemtypes/ssh_checks)<br>- [TELNET agent](/manual/config/items/itemtypes/telnet_checks)<br>- [Script](/manual/config/items/itemtypes/script)<br>- [Browser](/manual/config/items/itemtypes/browser)<br><br>Note that if a proxy is used and has timeouts [configured](/manual/distributed_monitoring/proxies#adding-proxies), the timeout settings of the proxy will override the global ones. If there are timeouts set for specific [items](/manual/config/items/item#configuration), they will override the proxy and global settings.|
|*Network timeouts for UI*|<|<|
| |*Communication*|How many seconds to wait before closing an idle socket (if a connection to Zabbix server has been established earlier, but frontend cannot finish data reading/sending operation during this time, the connection will be dropped). Allowed range: 1 - 300s (default: 3s).|
|^|*Connection*|How many seconds to wait before stopping an attempt to connect to Zabbix server. Allowed range: 1 - 30s (default: 3s).|
|^|*Media type test*|How many seconds to wait for a response when testing a media type. Allowed range: 1 - 300s (default: 65s).|
|^|*Script execution*|How many seconds to wait for a response when executing a script. Allowed range: 1 - 300s (default: 60s).<br>This timeout is for the entire script execution chain, which can be of various length. For example, if the script is executed on the agent, it is a roundtrip through server (possibly also proxy) to the agent and back.<br>For scripts that are executed on the agent, the [server](/manual/appendix/config/zabbix_server#timeout) or [proxy]((/manual/appendix/config/zabbix_proxy#timeout)) timeout applies.<br>For scripts that are executed on an active agent only, it is likely that the default server/proxy timeout must be raised. The server/proxy timeout must be higher than the active check refresh frequency, otherwise the server/proxy timeout may be exceeded before the active agent even receives the script.<br>See also: [Script timeout](/manual/web_interface/frontend_sections/alerts/scripts#script-timeout)|
|^|*Item test*|How many seconds to wait for returned data when testing an item. Allowed range: 1 - 600s (default: 60s).|
|^|*Scheduled report test*|How many seconds to wait for returned data when testing a scheduled report. Allowed range: 1 - 300s (default: 60s).|

[comment]: # ({/5a2ce09b-5efe6051})

[comment]: # ({5d9d0397-6905e224})
#### Images

The Images section displays all the images available in Zabbix. Images
are stored in the database.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_images.png){width="600"}

The *Type* dropdown allows you to switch between icon and background
images:

-   Icons are used to display [network
    map](/manual/config/visualization/maps/map) elements
-   Backgrounds are used as background images of network maps

**Adding image**

You can add your own image by clicking on the *Create icon* or *Create
background* button in the top right corner.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_img_upload.png)

Image attributes:

|Parameter|Description|
|--|--------|
|*Name*|Unique name of an image.|
|*Upload*|Select the file (PNG, JPEG, GIF, or WebP) from a local system to be uploaded to Zabbix.<br>*Note* that it may be possible to upload other formats that will be converted to PNG during upload. GD library is used for image processing, therefore formats that are supported depend on the library version used (2.0.28 or higher is required by Zabbix).|

::: noteclassic
Maximum size of the upload file is limited by the value of
ZBX\_MAX\_IMAGE\_SIZE that is 1024x1024 bytes or 1 MB.

The upload of an image may fail if the image size is close to 1 MB and
the `max_allowed_packet` MySQL configuration parameter is at a default
of 1MB. In this case, increase the
[max\_allowed\_packet](http://dev.mysql.com/doc/refman/5.5/en/server-system-variables.html#sysvar_max_allowed_packet)
parameter.
:::

[comment]: # ({/5d9d0397-6905e224})

[comment]: # ({40228f1c-f8d0c75f})
#### Icon mapping

This section allows creating the mapping of certain hosts with certain
icons. Host inventory field information is used to create the mapping.

The mappings can then be used in [network map
configuration](/manual/config/visualization/maps/map) to assign
appropriate icons to matching hosts automatically.

To create a new icon map, click on *Create icon map* in the top right
corner.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_icon_map.png){width="600"}

Configuration parameters:

|Parameter|Description|
|--|--------|
|*Name*|Unique name of icon map.|
|*Mappings*|A list of mappings. The order of mappings determines which one will have priority. You can move mappings up and down the list with drag-and-drop.|
|*Inventory field*|Host inventory field that will be looked into to seek a match.|
|*Expression*|Regular expression describing the match.|
|*Icon*|Icon to use if a match for the expression is found.|
|*Default*|Default icon to use.|

[comment]: # ({/40228f1c-f8d0c75f})

[comment]: # ({553ecd38-b9fd47e9})
#### Regular expressions

This section allows creating custom regular expressions that can be used
in several places in the frontend. See [Regular
expressions](/manual/regular_expressions) section for details.

[comment]: # ({/553ecd38-b9fd47e9})

[comment]: # ({44478c3a-cca854b5})
#### Trigger displaying options

This section allows customizing how trigger status is displayed in the
frontend and [trigger severity](/manual/config/triggers/severity) names
and colors.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_triggers.png)

|Parameter|Description|
|--|--------|
|*Use custom event status colors*|Checking this parameter turns on the customization of colors for acknowledged/unacknowledged problems.|
|*Unacknowledged PROBLEM events*,<br>*Acknowledged PROBLEM events*,<br>*Unacknowledged RESOLVED events*,<br>*Acknowledged RESOLVED events*|Enter new color code or click on the color to select a new one from the provided palette.<br>If *blinking* checkbox is marked, triggers will blink for some time upon the status change to become more visible.|
|*Display OK triggers for*|Time period for displaying OK triggers. Allowed range: 0 - 24 hours. [Time suffixes](/manual/appendix/suffixes), e.g. 5m, 2h, 1d, are supported.|
|*On status change triggers blink for*|Length of trigger blinking. Allowed range: 0 - 24 hours. [Time suffixes](/manual/appendix/suffixes), e.g. 5m, 2h, 1d, are supported.|
|*Not classified*,<br>*Information*,<br>*Warning*,<br>*Average*,<br>*High*,<br>*Disaster*|Custom severity names and/or colors to display instead of system default.<br>Enter new color code or click on the color to select a new one from the provided palette.<br><br>Note that custom severity names entered here will be used in all locales. If you need to translate them to other languages for certain users, see [Customizing trigger severities](/manual/config/triggers/customseverities) page.|

[comment]: # ({/44478c3a-cca854b5})

[comment]: # ({563631b6-09d9d657})
#### Geographical maps

This section allows selecting geographical map tile service provider and
configuring service provider settings for the Geomap [dashboard
widget](/manual/web_interface/frontend_sections/dashboards/widgets/geomap).
To provide visualization using the geographical maps, Zabbix uses
open-source JavaScript interactive maps library Leaflet. Please note
that Zabbix has no control over the quality of images provided by
third-party tile providers, including the predefined tile providers.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/geo_maps.png)

|Parameter|Description|
|--|--------|
|Tile provider|Select one of the available tile service providers or select *Other* to add another tile provider or self-hosted tiles (see [Using a custom tile service provider](#using_a_custom_tile_service_provider)).|
|Tile URL|The URL template (up to 2048 characters) for loading and displaying the tile layer on geographical maps.<br>This field is editable only if *Tile provider* is set to *Other*.<br><br>The following placeholders are supported:<br>*{s}* represents one of the available subdomains;<br>*{z}* represents zoom level parameter in the URL;<br>*{x}* and *{y}* represent tile coordinates;<br>*{r}* can be used to add "\@2x" to the URL to load retina tiles.<br><br>Example: `https://{s}.example.com/{z}/{x}/{y}{r}.png`|
|Attribution text|Tile provider attribution text to be displayed in a small text box on the map. This field is visible only if *Tile provider* is set to *Other*.|
|Max zoom level|Maximum zoom level of the map. This field is editable only if *Tile provider* is set to *Other*.|

[comment]: # ({/563631b6-09d9d657})

[comment]: # ({ef76d5b4-ef76d5b4})
##### Using a custom tile service provider

The Geomap widget is capable to load raster tile images from a custom
self-hosted or a third-party tile provider service. To use a custom
third-party tile provider service or a self-hosted tile folder or
server, select *Other* in the *Tile provider* field and specify the
custom URL in the *Tile URL* field using proper placeholders.

[comment]: # ({/ef76d5b4-ef76d5b4})

[comment]: # ({12805fef-72ef5238})
#### Modules

This section allows to administer custom, as well as built-in [frontend modules](/manual/extensions/frontendmodules).

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_modules.png){width="600"}

Click on *Scan directory* to register/unregister any custom modules.
Registered modules will appear in the list; unregistered modules will be removed from the list.

Click on the module status in the list to enable/disable a module.
You may also mass enable/disable modules by selecting them in the list and then clicking on the *Enable/Disable* buttons below the list.

Click on the module name in the list to view its [details](/devel/modules/file_structure/manifest) in a pop-up window.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_modules_details.png){width="600"}

Module status can also be updated in the module details pop-up window; to do this, mark/unmark the *Enabled* checkbox and then click on *Update*.

You may filter modules by name or status (enabled/disabled).

[comment]: # ({/12805fef-72ef5238})

[comment]: # ({372d4b47-0e5d17fd})
#### Connectors

This section allows to configure connectors for Zabbix data [streaming to external systems](/manual/config/export/streaming) over HTTP.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_connectors.png){width="600"}

Click on *Create connector* to configure a new [connector](/manual/config/export/streaming#configuration).

You may filter connectors by name or status (enabled/disabled). Click on the connector status in the list to enable/disable a connector. 
You may also mass enable/disable connectors by selecting them in the list and then clicking on the *Enable/Disable* buttons below the list.

[comment]: # ({/372d4b47-0e5d17fd})

[comment]: # ({1b4f7117-10e8eeaa})
#### Other

This section allows configuring miscellaneous other frontend parameters.

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_other.png)

|Parameter|Description|
|--|--------|
|*Frontend URL*|URL (up to 2048 characters) to Zabbix web interface.<br>This parameter is used by Zabbix web service for communication with frontend and should be specified to enable scheduled reports.|
|*Group for discovered hosts*|Hosts discovered by [network discovery](/manual/discovery/network_discovery) and [agent autoregistration](/manual/discovery/auto_registration) will be automatically placed in the host group, selected here.|
|*Default host inventory mode*|Default [mode](/manual/config/hosts/inventory) for host inventory. It will be followed whenever a new host or host prototype is created by server or frontend unless overridden during host discovery/autoregistration by the *Set host inventory mode* operation.|
|*User group for database down message*|User group for sending alarm message or 'None'.<br>Zabbix server depends on the availability of the backend database. It cannot work without a database. If the database is down, selected users can be notified by Zabbix. Notifications will be sent to the user group set here using the enabled user media entries. Notifications are transmitted using the following [media types](/manual/config/notifications/media) (when enabled): email; SMS; custom alert scripts. Even if a webhook media entry is configured and enabled, it will not trigger notifications.<br> Zabbix server will not stop; it will wait until the database is back again to continue processing.<br>Notification consists of the following content:<br>``[MySQL|PostgreSQL|Oracle] database <DB Name> [on <DB Host>:<DB Port>] is not available: <error message depending on the type of DBMS (database)>``<br><DB Host> is not added to the message if it is defined as an empty value and <DB Port> is not added if it is the default value ("0"). The alert manager (a special Zabbix server process) tries to establish a new connection to the database every 10 seconds. If the database is still down the alert manager repeats sending alerts, but not more often than every 15 minutes.|
|*Log unmatched SNMP traps*|Log [SNMP trap](/manual/config/items/itemtypes/snmptrap) if no corresponding SNMP interfaces have been found.|

[comment]: # ({/1b4f7117-10e8eeaa})

[comment]: # ({c7e83356-1ff15253})
##### Authorization

|Parameter|Description|
|--|--------|
|*Login attempts*|Number of unsuccessful login attempts before the possibility to log in gets blocked.|
|*Login blocking interval*|Period of time for which logging in will be prohibited when *Login attempts* limit is exceeded. Allowed range: 30 - 3600 seconds. [Time suffixes](/manual/appendix/suffixes), e.g. 90s, 5m, 1h, are supported.|

[comment]: # ({/c7e83356-1ff15253})

[comment]: # ({4200dccc-99496c72})
##### Storage of secrets

*Vault provider* parameter allows selecting secret management software for storing [user macro](/manual/config/macros/user_macros#configuration) values. Supported options:

- *HashiCorp Vault* (default)
- *CyberArk Vault*

See also: [Storage of secrets](/manual/config/secrets).

[comment]: # ({/4200dccc-99496c72})

[comment]: # ({7d0a44e4-2b1937dd})
##### Security

|Parameter|Description|
|--|--------|
|*Validate URI schemes*|Unmark this checkbox to disable URI scheme validation (enabled by default).<br>If marked, you can specify a comma-separated list of allowed URI schemes (default: http,https,ftp,file,mailto,tel,ssh). Applies to all fields in the frontend where URIs are used (for example, map element URLs).|
|*Use X-Frame-Options HTTP header*|Unmark this checkbox to disable the HTTP X-Frame-options header (not recommended).<br>If marked, you can specify the value of the HTTP X-Frame-options header. Supported values:<br>**SAMEORIGIN** (default) or **'self'** (must be single-quoted) - the page can only be displayed in a frame on the same origin as the page itself;<br>**DENY** or **'none'** (must be single-quoted) - the page cannot be displayed in a frame, regardless of the site attempting to do so;<br>**a string of space-separated hostnames**; adding **'self'** (must be single-quoted) to the list allows the page to be displayed in a frame on the same origin as the page itself.<br>Note that using **'self'** or **'none'** without single quotes will result in them being regarded as hostnames.|
|*Use iframe sandboxing*|Unmark this checkbox to disable putting the retrieved URL content into sandbox (not recommended).<br>If marked, you can specify the iframe sandboxing exceptions; unspecified restrictions will still be applied. If this field is empty, all sandbox attribute restrictions apply.<br>For more information, see the description of the [`sandbox`](https://www.w3.org/TR/2010/WD-html5-20100624/the-iframe-element.html#attr-iframe-sandbox) attribute.|

[comment]: # ({/7d0a44e4-2b1937dd})
