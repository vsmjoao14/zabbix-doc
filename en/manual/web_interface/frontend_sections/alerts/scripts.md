[comment]: # ({e4e11bc3-542796d3})

# 3 Scripts

[comment]: # ({/e4e11bc3-542796d3})

[comment]: # ({d3ba9214-58923c7d})
#### Overview

In the *Alerts > Scripts* section user-defined global scripts can be configured and maintained.

Global scripts, depending on the configured scope and also user permissions, are available for execution:

-   from the [host menu](/manual/web_interface/menu/host_menu) in various frontend locations (*Dashboard*, *Problems*, *Latest data*, *Maps*, etc.)
-   from the [event menu](/manual/web_interface/menu/event_menu)
-   can be run as an action operation

The scripts are executed on Zabbix agent, Zabbix server (proxy) or Zabbix server only
See also [Command execution](/manual/appendix/command_execution).

Both on Zabbix agent and Zabbix proxy remote scripts are disabled by default.
They can be enabled by:

-   For remote commands executed on Zabbix agent:
    - adding an AllowKey=system.run[<command>,\*] parameter for each allowed command in agent configuration, \* stands for wait and nowait mode;
-   For remote commands executed on Zabbix proxy:
    - **Warning: It is not required to enable remote commands on Zabbix proxy if remote commands are executed on Zabbix agent that is monitored by Zabbix proxy.** If, however, it is required to execute remote commands on Zabbix proxy, set *EnableRemoteCommands* parameter to '1' in the proxy configuration.

Global script execution on Zabbix server can be disabled by setting `EnableGlobalScripts=0` in [server configuration](/manual/appendix/config/zabbix_server).
For new installations, since Zabbix 7.0, global script execution on Zabbix server is disabled by default.

A listing of existing scripts with their details is displayed.

![](../../../../../assets/en/manual/web_interface/scripts.png){width="600"}

Displayed data:

|Column|Description|
|--|--------|
|*Name*|Name of the script. Clicking on the script name opens the script [configuration form](scripts#configuring_a_global_script).|
|*Scope*|Scope of the script - action operation, manual host action or manual event action. This setting determines where the script is available.|
|*Used in actions*|All actions where the script is used are displayed, (since Zabbix 7.0.4) preceded by the total number of these actions.<br>Clicking on the action name opens the action configuration form. If the user has no permissions to the action, the name is not clickable.|
|*Type*|Script type is displayed - *URL*, *Webhook*, *Script*, *SSH*, *Telnet* or *IPMI* command.|
|*Execute on*|It is displayed whether the script will be executed on Zabbix agent, Zabbix proxy or server, or Zabbix server only.|
|*Commands*|All commands to be executed within the script are displayed.<br>Nothing is displayed here for webhooks.|
|*User group*|The user group that the script is available to is displayed (or *All* for all user groups).|
|*Host group*|The host group that the script is available for is displayed (or *All* for all host groups).|
|*Host access*|The permission level for the host group is displayed - *Read* or *Write*. Only users with the required permission level will have access to executing the script.|

To configure a new script, click on the *Create script* button in the top right-hand corner.

[comment]: # ({/d3ba9214-58923c7d})

[comment]: # ({c3aba318-44c45ea0})
##### Mass editing options

A button below the list offers one mass-editing option:

-   *Delete* - delete the scripts

To use this option, mark the checkboxes before the respective scripts and click on *Delete*.

[comment]: # ({/c3aba318-44c45ea0})

[comment]: # ({3804292d-1c5dd978})
##### Using filter

You can use the filter to display only the scripts you are interested in.
For better search performance, data is searched with macros unresolved.

The *Filter* link is available above the list of scripts.
If you click on it, a filter becomes available where you can filter scripts by name and scope.

![](../../../../../assets/en/manual/web_interface/script_filter.png){width="600"}

[comment]: # ({/3804292d-1c5dd978})

[comment]: # ({aad43755-201a0633})
#### Configuring a global script

![](../../../../../assets/en/manual/web_interface/script.png){width="600"}

::: noteclassic
It is recommended to use [macro functions](/manual/config/macros/macro_functions) instead of plain macros in global scripts to enhance security, as macros are not automatically escaped.
:::

Script attributes:

|Parameter|<|Description|
|-|----------|----------------------------------------|
|*Name*|<|Unique name of the script.<br>E.g. `Clear /tmp filesystem`|
|*Scope*|<|Scope of the script - action operation, manual host action or manual event action. This setting determines where the script can be used - in remote commands of action operations, from the [host menu](/manual/web_interface/menu/host_menu) or from the [event menu](/manual/web_interface/menu/event_menu) respectively.<br>Setting the scope to 'Action operation' makes the script available for all users with access to *Alerts* > *Actions*.<br>If a script is actually used in an action, its scope cannot be changed away from 'action operation'.<br>**Macro support**<br>The scope affects the range of available macros. For example, user-related macros ({USER.\*}) are supported in scripts to allow passing information about the user that launched the script. However, they are not supported if the script scope is action operation, as action operations are executed automatically.<br>A {MANUALINPUT} macro allows to specify manual input at script execution time. It is supported for manual host action and manual event action scripts.<br>To find out which other macros are supported, do a search for 'Trigger-based notifications and commands/Trigger-based commands', 'Manual host action scripts' and 'Manual event action scripts' in the [supported macro](/manual/appendix/macros/supported_by_location) table. Note that if a macro may resolve to a value with spaces (for example, host name), don't forget to quote as needed.|
|*Menu path*|<|The desired menu path to the script. For example, `Default` or `Default/`, will display the script in the respective directory. Menus can be nested, e.g. `Main menu/Sub menu1/Sub menu2`. When accessing scripts through the host/event menu in monitoring sections, they will be organized according to the given directories.<br>This field is displayed only if 'Manual host action' or 'Manual event action' is selected as *Scope*.|
|*Type*|<|Click the respective button to select script type:<br>**URL**, **Webhook**, **Script**, **SSH**, **Telnet** or **[IPMI](/manual/config/notifications/action/operation/remote_command#ipmi_remote_commands)** command.<br> The type **URL** is available only when 'Manual host action' or 'Manual event action' is selected as *Scope*. |
| |Script type: **URL**|<|
|^|*URL*|Specify the URL for quick access from the [host menu](/manual/web_interface/menu/host_menu) or [event menu](/manual/web_interface/menu/event_menu).<br>[Macros](/manual/appendix/macros/supported_by_location) and custom [user macros](/manual/config/macros/user_macros) are supported. Macro support depends on the scope of the script (see *Scope* above).<br>Use the {MANUALINPUT} macro in this field to be able to specify manual input at script execution time, for example:<br>`http://{MANUALINPUT}/zabbix/zabbix.php?action=dashboard.view`<br>Macro values must not be URL-encoded. |
|^|*Open in new window*|Determines whether the URL should be opened in a new or the same browser tab.|
| |Script type: **Webhook**|<|
|^|*Parameters*|Specify the webhook variables as attribute-value pairs.<br>See also: [Webhook](/manual/config/notifications/media/webhook) media configuration.<br>[Macros](/manual/appendix/macros/supported_by_location) and custom [user macros](/manual/config/macros/user_macros) are supported in parameter values. Macro support depends on the scope of the script (see *Scope* above).|
|^|*Script*|Enter the JavaScript code in the modal editor that opens when clicking in the parameter field or on the pencil icon next to it.<br>Macro support depends on the scope of the script (see *Scope* above).<br>See also: [Webhook](/manual/config/notifications/media/webhook) media configuration, [Additional Javascript objects](/manual/config/items/preprocessing/javascript/javascript_objects).|
|^|*Timeout*|JavaScript execution timeout (1-60s, default 30s).<br>Time suffixes are supported, e.g. 30s, 1m.|
| |Script type: **Script**|<|
|^|*Execute on*|Click the respective button to execute the shell script on:<br>**Zabbix agent** - the script will be executed by Zabbix agent (if the system.run item is [allowed](/manual/config/items/restrict_checks)) on the host<br>**Zabbix proxy or server** - the script will be executed by Zabbix proxy or server - depending on whether the host is monitored by proxy or server.<br>It will be executed on the proxy if enabled by [EnableRemoteCommands](/manual/appendix/config/zabbix_proxy#enableremotecommands).<br>It will be executed on the server if global scripts are enabled by the [EnableGlobalScripts](/manual/appendix/config/zabbix_server#enableglobalscripts) server parameter.<br>**Zabbix server** - the script will be executed by Zabbix server only.<br>This option will not be available if global scripts are disabled by the [EnableGlobalScripts](/manual/appendix/config/zabbix_server#enableglobalscripts) server parameter.|
|^|*Commands*|Enter full path to the commands to be executed within the script.<br>Macro support depends on the scope of the script (see *Scope* above). Custom [user macros](/manual/config/macros/user_macros) are supported.|
| |Script type: **SSH**|<|
|^|*Authentication method*|Select authentication method - password or public key.|
|^|*Username*|Enter the username.|
|^|*Password*|Enter the password.<br>This field is available if 'Password' is selected as the authentication method.|
|^|*Public key file*|Enter the path to the public key file.<br>This field is available if 'Public key' is selected as the authentication method.|
|^|*Private key file*|Enter the path to the private key file.<br>This field is available if 'Public key' is selected as the authentication method.|
|^|*Passphrase*|Enter the passphrase.<br>This field is available if 'Public key' is selected as the authentication method.|
|^|*Port*|Enter the remote SSH service port on the target host that Zabbix will connect to.|
|^|*Commands*|Enter the commands.<br>Macro support depends on the scope of the script (see *Scope* above). Custom [user macros](/manual/config/macros/user_macros) are supported.|
| |Script type: **Telnet**|<|
|^|*Username*|Enter the username.|
|^|*Password*|Enter the password.|
|^|*Port*|Enter the remote Telnet service port on the target host that Zabbix will connect to.|
|^|*Commands*|Enter the commands.<br>Macro support depends on the scope of the script (see *Scope* above). Custom [user macros](/manual/config/macros/user_macros) are supported.|
| |Script type: **IPMI**|<|
|^|*Command*|Enter the IPMI command.<br>Macro support depends on the scope of the script (see *Scope* above). Custom [user macros](/manual/config/macros/user_macros) are supported.|
|*Description*|<|Enter a description for the script.|
|*Host group*|<|Select the host group that the script will be available for (or *All* for all host groups).|
|*User group*|<|Select the user group that the script will be available to (or *All* for all user groups).<br>This field is displayed only if 'Manual host action' or 'Manual event action' is selected as *Scope*.|
|*Required host permissions*|<|Select the permission level for the host group - *Read* or *Write*. Only users with the required permission level will have access to executing the script.<br>This field is displayed only if 'Manual host action' or 'Manual event action' is selected as *Scope*.|
|*Advanced configuration*|<|Click on the *Advanced configuration* label to display [advanced configuration](#advanced-configuration) options.<br>This field is displayed only if 'Manual host action' or 'Manual event action' is selected as *Scope*.|

[comment]: # ({/aad43755-201a0633})

[comment]: # ({cdcf3a33-71b76cf1})
#### Advanced configuration

Advanced configuration options are available in a collapsible *Advanced configuration* section:

![](../../../../../assets/en/manual/web_interface/script_advanced.png){width="600"}

|Parameter|Description|
|----------|----------------------------------------|
|*Enable user input*|Mark the checkbox to enable manual user input before executing the script.<br>Manual user input will replace the {MANUALINPUT} macro value in the script.<br>See also: [Manual user input](#manual-user-input).|
|*Input prompt*|Enter custom text prompting for custom user input. This text will be displayed above the input field in the *Manual input* popup.<br>To see a preview of the *Manual input* popup, click on *Test user input*. The preview also allows to test if the input string complies with the input validation rule (see parameters below).<br>Macro and user macro support depends on the scope of the script (see *Scope* in general script configuration parameters).|
|*Input type*|Select the manual input type:<br>**String** - single string;<br>**Dropdown** - value is selected from multiple dropdown options.|
|*Dropdown options*|Enter unique values for the user input dropdown in a comma-delimited list.<br>To include an empty option in the dropdown, add an extra comma at the beginning, middle, or end of the list.<br>This field is displayed only if 'Dropdown' is selected as *Input type*.|
|*Default input string*|Enter the default string for user input (or none).<br>This field will be validated against the regular expression provided in the *Input validation rule* field.<br>The value entered here will be displayed by default in the *Manual input* popup.<br>This field is displayed only if 'String' is selected as *Input type*.|
|*Input validation rule*|Enter a regular expression to validate the user input string.<br>Global regular expressions are supported.<br>This field is displayed only if 'String' is selected as *Input type*.|
|*Enable confirmation*|Mark the checkbox to display a confirmation message before executing the script. This feature might be especially useful with potentially dangerous operations (like a reboot script) or ones that might take a long time.|
|*Confirmation text*|Enter custom confirmation text for the confirmation popup enabled with the checkbox above (for example, *Remote system will be rebooted. Are you sure?*). To see how the text will look like, click on *Test confirmation* next to the field.<br>[Macros](/manual/appendix/macros/supported_by_location) and custom [user macros](/manual/config/macros/user_macros) are supported.<br>*Note:* the macros will not be expanded when testing the confirmation message.|

If both manual user input and a confirmation message are configured, they will be displayed in consecutive popup windows.

[comment]: # ({/cdcf3a33-71b76cf1})

[comment]: # ({90545584-346cf40f})
#### Manual user input

Manual user input allows to supply a custom parameter on each execution of the script.
This saves the necessity to create multiple similar user scripts with only a single parameter difference.

For example, you may want to supply a different integer or a different URL address to the script during execution.

To enable manual user input:

-   use the {MANUALINPUT} macro in the script (commands, script, script parameter) where required; or in the URL field of URL scripts;
-   in [advanced script configuration](#advanced-configuration), enable manual user input and configure input options.

With user input enabled, before script execution, a *Manual input* popup will appear to the user asking to supply a custom value.
The supplied value will replace {MANUALINPUT} in the script.

Depending on the configuration, the user will be asked to enter a string value:

![](../../../../../assets/en/manual/web_interface/manual_input_field.png)

Or select the value from a dropdown of pre-determined options:

![](../../../../../assets/en/manual/web_interface/manual_input_field2.png)

Manual user input is available only for scripts where the scope is 'Manual host action' or 'Manual event action'.

[comment]: # ({/90545584-346cf40f})

[comment]: # ({a5032892-ca68e16a})
#### Script execution and result

Scripts run by Zabbix server are executed in the order described in the [command execution page](/manual/appendix/command_execution).

The script result is displayed in a pop-up window that appears after the script is run.
The return value of the script is a standard output:

-   If the script finishes successfully ([exit code](/manual/appendix/command_execution#exit-code-checking) `0`), the return value is limited to 16MB (including trailing whitespace that is truncated).
-   If the script exits with an error (non-zero exit code), the return value is a standard error limited to 2KB.

Zabbix does not store extended script output by default.
To preserve full output details, you can implement logging within the script itself (e.g., redirect output to a local log file).

Note that for scripts executed either on Zabbix server or Zabbix proxy, [database limits](/manual/config/items/item#text-data-limits) also apply.

Below is an example of a script and the result window:

```bash
uname -v
/tmp/non_existing_script.sh
echo "This script was started by {USER.USERNAME}"
```

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/script_result.png)

The script result does not display the script itself.

[comment]: # ({/a5032892-ca68e16a})

[comment]: # ({e2de8f0f-5b600786})
#### Script timeout on Zabbix agent

You may encounter a situation when a timeout occurs while executing a script.

See an example of a script running on Zabbix agent and the result window below:

```bash
sleep 5
df -h
```

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/script_timeout_1.png)

The error message, in this case, is the following:

```default
Timeout while executing a shell script.
```

To avoid such situations, it is advised to optimize the script itself (in the example above, "5") instead of adjusting the `Timeout` parameter in [Zabbix agent configuration](/manual/appendix/config/zabbix_agentd#timeout) and [Zabbix server configuration](/manual/appendix/config/zabbix_server#timeout).

In case the `Timeout` parameter has been changed in [Zabbix agent configuration](/manual/appendix/config/zabbix_agentd), the following error message will appear:

```default
Get value from agent failed: ZBX_TCP_READ() timed out.
```

It means that the modification has been made in [Zabbix agent configuration](/manual/appendix/config/zabbix_agentd), but it is required to modify the `Timeout` parameter in [Zabbix server configuration](/manual/appendix/config/zabbix_server) as well.

[comment]: # ({/e2de8f0f-5b600786})

[comment]: # ({9970c016-f4f6f7e1})

#### Script timeout on active agents

It is possible to execute [scripts](/manual/web_interface/frontend_sections/alerts/scripts) on agents operating in active mode only (since Zabbix 7.0).
Once the script execution is triggered by action [operation](/manual/config/notifications/action/operation) or manual script execution, the command is included in active check configuration and executed once the active agent receives it. 

Manual scripts are sent to the active agent along with the server/proxy timeout for script execution. Please increase the default [server](/manual/appendix/config/zabbix_server#timeout)/[proxy](/manual/appendix/config/zabbix_proxy#timeout) timeout for script execution. 
The timeout must be higher than the active check refresh frequency, otherwise the timeout is exceeded before the active agent receives the script and is able to return the result.

[comment]: # ({/9970c016-f4f6f7e1})

[comment]: # ({b2fcdb2b-0b38e381})
#### Script timeout on Zabbix server/proxy

See an example of a script running on Zabbix server and the result window below:

```bash
sleep 11
df -h
```

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/script_timeout_3.png)

It is also advised to optimize the script itself (instead of adjusting `TrapperTimeout` parameter to a corresponding value (in our case, > `11`) by modifying the [Zabbix server configuration](/manual/appendix/config/zabbix_server)).

[comment]: # ({/b2fcdb2b-0b38e381})
