[comment]: # aside:1

[comment]: # ({7f905125-2fbbc9a6})
# Media type object

The following objects are directly related to the `mediatype` API.

[comment]: # ({/7f905125-2fbbc9a6})

[comment]: # ({9ec51e42-4630c87a})
### Media type

The media type object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|mediatypeid|ID|ID of the media type.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*<br>- *required* for update operations|
|name|string|Name of the media type.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|
|type|integer|Transport used by the media type.<br><br>Possible values:<br>0 - Email;<br>1 - Script;<br>2 - SMS;<br>4 - Webhook.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|
|exec\_path|string|Name of the script file (e.g., notification.sh) that is located in the directory specified in the [AlertScriptsPath](/manual/appendix/config/zabbix_server#alertscriptspath) server configuration parameter.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "Script"|
|gsm\_modem|string|Serial device name of the GSM modem.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "SMS"|
|passwd|string|Authentication password.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `smtp_authentication` is set to "Normal password"|
|provider|integer|Email provider.<br><br>Possible values:<br>0 - *(default)* Generic SMTP;<br>1 - Gmail;<br>2 - Gmail relay;<br>3 - Office365;<br>4 - Office365 relay.|
|smtp\_email|string|Email address from which notifications will be sent.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "Email"|
|smtp\_helo|string|SMTP HELO.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Email"|
|smtp\_server|string|SMTP server.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "Email"|
|smtp\_port|integer|SMTP server port to connect to.<br><br>Default: 25.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Email"|
|smtp\_security|integer|SMTP connection security level to use.<br><br>Possible values:<br>0 - *(default)* None;<br>1 - STARTTLS;<br>2 - SSL/TLS.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Email"|
|smtp\_verify\_host|integer|SSL verify host for SMTP.<br><br>Possible values:<br>0 - *(default)* No;<br>1 - Yes.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `smtp_security` is set to "STARTTLS" or "SSL/TLS"|
|smtp\_verify\_peer|integer|SSL verify peer for SMTP.<br><br>Possible values:<br>0 - *(default)* No;<br>1 - Yes.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `smtp_security` is set to "STARTTLS" or "SSL/TLS"|
|smtp\_authentication|integer|SMTP authentication method to use.<br><br>Possible values:<br>0 - *(default)* None;<br>1 - Normal password.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Email"|
|status|integer|Whether the media type is enabled.<br><br>Possible values:<br>0 - *(default)* Enabled;<br>1 - Disabled.|
|username|string|User name.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `smtp_authentication` is set to "Normal password"|
|maxsessions|integer|The maximum number of alerts that can be processed in parallel.<br><br>Possible values if `type` is set to "SMS": 1.<br><br>Possible values if `type` is set to "Email", "Script", or "Webhook": 0-100.<br><br>Default: 1.|
|maxattempts|integer|The maximum number of attempts to send an alert.<br><br>Possible values: 1-100.<br><br>Default: 3.|
|attempt\_interval|string|The interval between retry attempts.<br>Accepts seconds and time unit with suffix.<br><br>Possible values: 0-1h.<br><br>Default: 10s.|
|content\_type<br>(deprecated)|integer|This parameter is deprecated, please use `message_format` instead.<br>Message format.<br><br>Possible values:<br>0 - Plain text;<br>1 - *(default)* HTML.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Email"|
|message\_format|integer|Message format.<br><br>Possible values:<br>0 - Plain text;<br>1 - *(default)* HTML.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Email"|
|script|text|Webhook script body (JavaScript).<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "Webhook"|
|timeout|string|Webhook script timeout.<br>Accepts seconds and time unit with suffix.<br><br>Possible values: 1-60s.<br><br>Default: 30s.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Webhook"|
|process\_tags|integer|Process JSON property values in Webhook script response as tags. These tags are added to any existing problem tags.<br><br>Possible values:<br>0 - *(default)* Ignore webhook script response;<br>1 - Process webhook script response as tags.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Webhook"|
|show\_event\_menu|integer|Include an entry in the [event menu](/manual/web_interface/menu/event_menu) that links to a custom URL. Also adds the `urls` property to the output of [problem.get](/manual/api/reference/problem/get) and [event.get](/manual/api/reference/event/get).<br><br>Possible values:<br>0 - *(default)* Do not include event menu entry or `urls` property;<br>1 - Include event menu entry and `urls` property.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Webhook"|
|event\_menu\_url|string|URL used in the [event menu](/manual/web_interface/menu/event_menu) entry and in the `urls` property returned by [problem.get](/manual/api/reference/problem/get) and [event.get](/manual/api/reference/event/get).<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `show_event_menu` is set to "Include event menu entry and `urls` property"|
|event\_menu\_name|string|Name used for the [event menu](/manual/web_interface/menu/event_menu) entry and in the `urls` property returned by [problem.get](/manual/api/reference/problem/get) and [event.get](/manual/api/reference/event/get).<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `show_event_menu` is set to "Include event menu entry and `urls` property"|
|parameters|array|[Webhook](#webhook-parameters) or [script](#script-parameters) parameters.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `type` is set to "Webhook" or "Script"|
|description|text|Media type description.|

[comment]: # ({/9ec51e42-4630c87a})

[comment]: # ({5c4793a6-46e1e59a})
#### Webhook parameters

Webhook parameters have the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|name|string|Parameter name.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required*|
|value|string|Parameter value, supports macros.<br>Supported macros are described on the [Supported macros](/manual/appendix/macros/supported_by_location) page.|

[comment]: # ({/5c4793a6-46e1e59a})

[comment]: # ({4cfef326-parameters})
#### Script parameters

Script parameters have the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|sortorder|integer|The order in which parameter values will be passed to the script as command-line arguments, starting with 0 as the first one.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required*|
|value|string|Parameter value, supports macros.<br>Supported macros are described on the [Supported macros](/manual/appendix/macros/supported_by_location) page.|

[comment]: # ({/4cfef326-parameters})

[comment]: # ({d7fc3785-9c81491f})
### Message template

The message template object defines a template that will be used as a
default message for action operations to send a notification. It has the
following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|eventsource|integer|Event source.<br><br>Possible values:<br>0 - Triggers;<br>1 - Discovery;<br>2 - Autoregistration;<br>3 - Internal;<br>4 - Services.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required*|
|recovery|integer|Operation mode.<br><br>Possible values:<br>0 - Operations;<br>1 - Recovery operations;<br>2 - Update operations.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required*|
|subject|string|Message subject.|
|message|string|Message text.|

[comment]: # ({/d7fc3785-9c81491f})
