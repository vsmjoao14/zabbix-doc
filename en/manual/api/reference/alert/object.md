[comment]: # aside:1

[comment]: # ({6f7a4854-05585755})
# Alert object

The following objects are directly related to the `alert` API.

[comment]: # ({/6f7a4854-05585755})

[comment]: # ({c99eb067-933fed24})
### Alert

::: noteclassic
Alerts are created by Zabbix server and cannot be modified via the API.
:::

The alert object contains information about whether certain action
operations have been executed successfully. It has the following
properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|alertid|ID|ID of the alert.|
|actionid|ID|ID of the action that generated the alert.|
|alerttype|integer|Alert type.<br><br>Possible values:<br>0 - message;<br>1 - remote command.|
|clock|timestamp|Time when the alert was generated.|
|error|string|Error text if there are problems sending a message or running a command.|
|esc\_step|integer|Action escalation step during which the alert was generated.|
|eventid|ID|ID of the event that triggered the action.|
|mediatypeid|ID|ID of the media type that was used to send the message.|
|message|text|Message text.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `alerttype` is set to "message"|
|retries|integer|Number of times Zabbix tried to send the message.|
|sendto|string|Address, user name or other identifier of the recipient.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `alerttype` is set to "message"|
|status|integer|Status indicating whether the action operation has been executed successfully.<br><br>Possible values if `alerttype` is set to "message":<br>0 - message not sent;<br>1 - message sent;<br>2 - failed after a number of retries;<br>3 - new alert is not yet processed by alert manager.<br><br>Possible values if `alerttype` is set to "remote command":<br>0 - command not run;<br>1 - command run;<br>2 - tried to run the command on Zabbix agent, but it was unavailable.|
|subject|string|Message subject.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *supported* if `alerttype` is set to "message"|
|userid|ID|ID of the user that the message was sent to.|
|p\_eventid|ID|ID of problem event, which generated the alert.|
|acknowledgeid|ID|ID of acknowledgment, which generated the alert.|

[comment]: # ({/c99eb067-933fed24})
