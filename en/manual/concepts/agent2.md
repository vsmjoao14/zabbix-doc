[comment]: # ({d60be363-d60be363})
# 3 Agent 2

[comment]: # ({/d60be363-d60be363})

[comment]: # ({72fba9e6-734dc3ed})
#### Overview

Zabbix agent 2 is a new generation of [Zabbix agent](/manual/concepts/agent), written in Go (with some C code reused from Zabbix agent).
It is designed to:

-   Reduce the number of TCP connections.
-   Provide improved [concurrency of checks](#check-concurrency).
-   Be easily extendable with [plugins](/manual/extensions/plugins), which provide simple checks with minimal code and support complex checks consisting of long-running scripts and standalone data gathering with periodic reporting.
-   Function as a replacement for Zabbix agent, supporting all previous features.

All metrics supported by Zabbix agent 2 are collected by plugins.

[comment]: # ({/72fba9e6-734dc3ed})

[comment]: # ({1b14c074-eaa0f2bb})
##### Passive and active checks

Zabbix agent 2 supports [passive and active checks](/manual/concepts/agent#passive-and-active-checks), similarly to Zabbix agent.
Additionally, Zabbix agent 2 active checks support [flexible/scheduling intervals](/manual/config/items/item/custom_intervals) and [check concurrency](#check-concurrency) within one active server.

::: noteclassic
  By default, after a restart, Zabbix agent 2 will schedule the first data collection for active checks at a conditionally random time 
  within the item's update interval to prevent spikes in resource usage. To perform active checks that do not have 
  *Scheduling* [update interval](/manual/config/items/item/custom_intervals#scheduling-intervals) immediately after the agent restart, 
  set `ForceActiveChecksOnStart` parameter (global-level) or `Plugins.<Plugin name>.System.ForceActiveChecksOnStart` (affects only specific plugin checks) 
  in the [configuration file](/manual/appendix/config/zabbix_agent2). Plugin-level parameter, if set, will override the global parameter. 
:::

[comment]: # ({/1b14c074-eaa0f2bb})

[comment]: # ({05315122-05ea1336})
##### Check concurrency

Checks from different plugins can be executed concurrently. The number
of concurrent checks within one plugin is limited by the plugin capacity
setting. Each plugin may have a hardcoded capacity setting (1000 being
default) that can be lowered using the `Plugins.<PluginName>.System.Capacity=N` setting in the *Plugins*
configuration [parameter](#configuration-file).

[comment]: # ({/05315122-05ea1336})

[comment]: # ({ec9f8f5e-a2064519})
#### Supported platforms

For supported platforms, refer to the [Requirements](/manual/installation/requirements#supported-platforms) page.

[comment]: # ({/ec9f8f5e-a2064519})

[comment]: # ({873a3d8f-72764340})
#### Agent 2 on UNIX-like systems

Zabbix agent 2 on UNIX-like systems is run on the host being monitored.

[comment]: # ({/873a3d8f-72764340})

[comment]: # ({67720010-cabc0f5f})
##### Installation

Zabbix agent 2 can be installed on Linux-based systems using one of the following methods:

-   [Zabbix packages](https://www.zabbix.com/download?zabbix=7.0) - select the Agent 2 component (after selecting your Zabbix version, OS distribution, and OS version) and follow the instructions.
-   [Zabbix sources](https://www.zabbix.com/download_sources#70LTS) - download the source files and compile the agent by [configuring](/manual/installation/install#configure-the-sources) with the `--enable-agent2` option.

::: noteclassic
The monitoring capabilities of Zabbix agent 2 can be extended with loadable plugins, which are available separately.
For details, see [Loadable plugins](/manual/extensions/plugins#loadable-plugins).
:::

::: noteimportant
Since Zabbix 7.0.5, Zabbix agent 2 packages are no longer available for [RHEL 6](https://repo.zabbix.com/zabbix/6.0/rhel/6/x86_64/) due to Go 1.22 (and newer) being incompatible with GCC 4.4.7 provided by RHEL 6, which results in compilation errors.
Note, however, that [Zabbix agent packages](/manual/installation/install_from_packages/rhel) are still supported.
:::

[comment]: # ({/67720010-cabc0f5f})

[comment]: # ({f79f1140-8b65e9b6})
##### If installed as package

Zabbix agent 2 runs as a foreground process and relies on an external service manager (e.g., systemd) for background execution;
Zabbix agent 2 does not have built-in daemonization support on Linux.

The agent can be started by executing:

    systemctl start zabbix-agent2

To stop, restart, or check the status of Zabbix agent 2, use
the following commands:

    systemctl stop zabbix-agent2
    systemctl restart zabbix-agent2
    systemctl status zabbix-agent2

[comment]: # ({/f79f1140-8b65e9b6})

[comment]: # ({2208a6cd-8774d810})
##### Start up manually

You can start Zabbix agent by locating the zabbix\_agent2 binary and running it directly; for example:

    zabbix_agent2

[comment]: # ({/2208a6cd-8774d810})

[comment]: # ({27b40128-802c2766})
#### Agent 2 on Windows systems

Zabbix agent 2 runs as a standalone process; however, it can also be run as a Windows service.

[comment]: # ({/27b40128-802c2766})

[comment]: # ({d3593e47-e7f8f342})
##### Installation

Zabbix agent 2 can be installed on Windows using one of the following methods:

-   [Pre-compiled Zabbix agent binaries](https://www.zabbix.com/download_agents?version=7.0+LTS) - download the agent MSI installer package and follow the instructions on the [Windows agent installation from MSI](/manual/installation/install_from_packages/win_msi) page.
-   [Zabbix sources](https://www.zabbix.com/download_sources#70LTS) - download the source files and follow the instructions on the [Building Zabbix agent 2 on Windows](/manual/installation/install/building_zabbix_agent_2_on_windows) page.

::: noteclassic
The monitoring capabilities of Zabbix agent 2 can be extended with loadable plugins, which are available separately.
For details, see [Loadable plugins](/manual/extensions/plugins#loadable-plugins).
:::

See the [Zabbix agent on Microsoft Windows](/manual/appendix/install/windows_agent#installing_agent_as_windows_service) page for additional details on installing Zabbix agent 2 (from a ZIP archive) as a Windows service.

[comment]: # ({/d3593e47-e7f8f342})

[comment]: # ({9893a40f-45c02f12})
#### Options

The following command-line parameters can be used with Zabbix agent 2:

|Parameter|Description|
|--|--------|
|**UNIX and Windows agent**|<|
|-c --config <config-file>|Path to the configuration file.<br>You may use this option to specify a configuration file that is not the default one.<br>On UNIX, default is /usr/local/etc/zabbix\_agent2.conf or as set by [compile-time](/manual/installation/install#installing_zabbix_daemons) variables *--sysconfdir* or *--prefix*<br>On Windows, default is C:\\Program Files\\Zabbix Agent 2\\zabbix\_agent2.conf|
|-f --foreground|Run Zabbix agent in foreground (default: true).|
|-p --print|Print known items and exit.<br>*Note*: To return [user parameter](/manual/config/items/userparameters) results as well, you must specify the configuration file (if it is not in the default location).|
|-t --test <item key>|Test specified item and exit.<br>*Note*: To return [user parameter](/manual/config/items/userparameters) results as well, you must specify the configuration file (if it is not in the default location).|
|-T --test-config|Validate configuration file and exit.|
|-h --help|Print help information and exit.|
|-v --verbose|Print debugging information. Use this option with -p and -t options.|
|-V --version|Print agent version and license information.|
|-R --runtime-control <option>|Perform administrative functions. See [runtime control](/manual/concepts/agent2#runtime_control).|
|**Windows agent only**|<|
|-m --multiple-agents|Use multiple agent instances (with -i, -d, -s, -x options).<br>To distinguish service names of instances, each service name will include the Hostname value from the specified configuration file.|
|-S --startup-type <value>|Set the startup type of the Zabbix Windows agent service. Allowed values:<br>`automatic` - *(default)* start the service automatically at Windows startup;<br>`delayed` - delay starting the service after the automatically started services have completed startup;<br>`manual` - start the service manually (by a user or application);<br>`disabled` - disable the service, so that it cannot be started by a user or application.<br>You may use this option together with the -i option, or separately to modify the startup type of an already installed service.|
|-i --install|Install Zabbix Windows agent as service.|
|-d --uninstall|Uninstall Zabbix Windows agent service.|
|-s --start|Start Zabbix Windows agent service.|
|-x --stop|Stop Zabbix Windows agent service.|


Specific **examples** of using command-line parameters:

-   print all built-in agent items with values
-   test a user parameter with "mysql.ping" key defined in the specified configuration file
-   installing a "Zabbix Agent" service for Windows using the default
    path to configuration file C:\\Program Files\\Zabbix Agent 2\\zabbix\_agent2.conf
-   modifying the startup type of an installed "Zabbix Agent" service for Windows
    using the configuration file zabbix\_agent2.conf located in the same
    folder as agent executable

```bash
zabbix_agent2 --print
zabbix_agent2 -t "mysql.ping" -c /etc/zabbix/zabbix_agentd.conf
zabbix_agent2.exe -i
zabbix_agent2.exe -c zabbix_agent2.conf -S delayed
```

[comment]: # ({/9893a40f-45c02f12})

[comment]: # ({cb3974d3-11aa0de0})
##### Runtime control

Runtime control provides some options for remote control.

|Option|Description|
|--|--------|
|log\_level\_increase|Increase log level.|
|log\_level\_decrease|Decrease log level.|
|metrics|List available metrics.|
|version|Display agent version.|
|userparameter\_reload|Reload values of the *UserParameter* and *Include* options from the current configuration file.|
|help|Display help information on runtime control.|

Examples:

-   increasing log level for agent 2
-   print runtime control options

```bash
zabbix_agent2 -R log_level_increase
zabbix_agent2 -R help
```

Since Zabbix 7.0.17, agent 2 runtime control commands write output to `stdout` (standard output) instead of `stderr` (standard error).

[comment]: # ({/cb3974d3-11aa0de0})

[comment]: # ({6a884732-77e9b590})
#### Configuration file

The configuration parameters of Zabbix agent 2 mostly match those of Zabbix agent, with some exceptions:

|Parameters|<|Description|
|-|---------|----------|
|Zabbix agent 2-specific configuration parameters |<|<|
| |*ControlSocket* |The runtime control socket path. Zabbix agent 2 uses a control socket for [runtime commands](#runtime_control). |
| |*EnablePersistentBuffer*,<br>*PersistentBufferFile*,<br>*PersistentBufferPeriod* |These parameters are used to configure persistent storage on Zabbix agent 2 for active items. |
| |*ForceActiveChecksOnStart* |Determines whether the agent should perform active checks immediately after restart or spread evenly over time. |
| |*Plugins* |Plugins may have their own parameters, in the format `Plugins.<Plugin name>.<Parameter>=<value>`. A common plugin parameter is `System.Capacity`, setting the limit of checks that can be executed at the same time. |
| |*StatusPort* |The port Zabbix agent 2 will be listening on for HTTP status request and display of a list of configured plugins and some internal parameters. |
|Zabbix agent-specific configuration parameters not supported on Zabbix agent 2 |<|<|
| |*AllowRoot*,<br>*User* |Not supported on Zabbix agent 2 because it does not support daemonization. |
| |*EnableRemoteCommands* |Deprecated; the `AllowKey` and `DenyKey` parameters are used instead in both agents. |
| |*ListenBacklog* |Used in Zabbix agent to define the maximum number of pending connections in the TCP queue. Not supported on Zabbix agent 2.|
| |*LoadModule*,<br>*LoadModulePath* |Loadable modules are not supported on Zabbix agent 2. |
| |*MaxLinesPerSecond*,<br>*LogRemoteCommands* |In Zabbix agent 2, `Plugins.Log.MaxLinesPerSecond` and `Plugins.SystemRun.LogRemoteCommands` are used instead. |
| |*StartAgents* |This parameter is used in Zabbix agent to increase passive check concurrency or disable them. In Zabbix agent 2, the concurrency is configured at a plugin level and can be limited by a capacity setting. Passive checks are disabled in Zabbix Agent 2 if the `Server` parameter is not specified.|

For more details, see the configuration file options for [Zabbix agent2](/manual/appendix/config/zabbix_agent2).

[comment]: # ({/6a884732-77e9b590})

[comment]: # ({c8c94187-472820ac})
#### Exit codes

Zabbix agent 2 can also be compiled with older OpenSSL versions (1.0.1, 1.0.2).

In this case Zabbix provides mutexes for locking in OpenSSL. If a mutex
lock or unlock fails then an error message is printed to the standard
error stream (STDERR) and Agent 2 exits with return code 2 or 3,
respectively.

[comment]: # ({/c8c94187-472820ac})
