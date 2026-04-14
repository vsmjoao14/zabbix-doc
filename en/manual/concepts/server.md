[comment]: # ({cbb57ea2-cbb57ea2})
# 1 Server

[comment]: # ({/cbb57ea2-cbb57ea2})

[comment]: # ({2cda5be3-0e549571})
#### Overview

Zabbix server is the central process of Zabbix software.

The server performs the polling and trapping of data, it calculates triggers, sends notifications to users.
It is the central component to which Zabbix agents and proxies report data on availability and integrity of systems.
The server can itself remotely check networked services (such as web servers and mail servers) using simple service checks.

The server is the central repository in which all configuration, statistical and operational data is stored, and it is the entity in Zabbix that will actively alert administrators when problems arise in any of the monitored systems.

The functioning of a basic Zabbix server is broken into three distinct
components; they are: Zabbix server, web frontend and database storage.

All of the configuration information for Zabbix is stored in the database, which both the server and the web frontend interact with.
For example, when you create a new item using the web frontend (or API) it is added to the items table in the database.
Then, about once a minute Zabbix server will query the items table for a list of the items which are active that is then stored in a cache within the Zabbix server.
This is why it can take up to two minutes for any changes made in Zabbix frontend to show up in the latest data section.

[comment]: # ({/2cda5be3-0e549571})

[comment]: # ({c20247df-c20247df})
#### Running server

[comment]: # ({/c20247df-c20247df})

[comment]: # ({ec500727-1314fd6f})
##### If installed as package

Zabbix server runs as a daemon process.
The server can be started by executing:

```bash
systemctl start zabbix-server
```

This will work on most of GNU/Linux systems.
On other systems you may need to run:

```bash
/etc/init.d/zabbix-server start
```

Similarly, for stopping/restarting/viewing status, use the following commands:

    systemctl stop zabbix-server
    systemctl restart zabbix-server
    systemctl status zabbix-server

[comment]: # ({/ec500727-1314fd6f})

[comment]: # ({e17a853f-bbb4c5d8})
##### Start up manually

If the above does not work you have to start it manually.
Find the path to the zabbix\_server binary and execute:

```bash
zabbix_server
```

You can use the following command-line parameters with Zabbix server:

```bash
-c --config <file>              path to the configuration file (default is /usr/local/etc/zabbix_server.conf)
-f --foreground                 run Zabbix server in foreground
-R --runtime-control <option>   perform administrative functions
-T --test-config                validate configuration file and exit
-h --help                       give this help
-V --version                    display version number
```

Examples of running Zabbix server with command-line parameters:

```bash
zabbix_server -c /usr/local/etc/zabbix_server.conf
zabbix_server --help
zabbix_server -V
```

[comment]: # ({/e17a853f-bbb4c5d8})

[comment]: # ({8f2c24c1-a339702b})
##### Runtime control

Runtime control options:

|Option|Description|Target|
|--|------|------|
|config\_cache\_reload|Reload configuration cache. Ignored if cache is being currently loaded.| |
|diaginfo\[=<**section**>\]|Gather diagnostic information in the server log file.|**historycache** - history cache statistics<br>**valuecache** - value cache statistics<br>**preprocessing** - preprocessing manager statistics<br>**alerting** - alert manager statistics<br>**lld** - LLD manager statistics<br>**locks** - list of mutexes (is empty on *BSD* systems)<br>**connector** - statistics for connectors with the largest queue|
|ha\_status|Log high availability (HA) cluster status.| |
|ha\_remove\_node=target|Remove the high availability (HA) node specified by its name or ID.<br>Note that active/standby nodes cannot be removed.|**target** - name or ID of the node (can be obtained by running ha\_status)|
|ha\_set\_failover\_delay=delay|Set high availability (HA) failover delay.<br>[Time suffixes](/manual/appendix/suffixes) are supported, e.g. 10s, 1m.| |
|proxy\_config\_cache\_reload[=<**target**>]|Reload proxy configuration cache.|**target** - comma-delimited list of proxy names<br>If no target is specified, reload configuration for all proxies|
|secrets\_reload|Reload secrets from Vault.| |
|service\_cache\_reload|Reload the service manager cache.| |
|snmp\_cache\_reload|Reload SNMP cache — clear SNMP engine properties (engine time, engine boots, engine id, credentials) for all hosts. Use to force a global cache clear when troubleshooting SNMP issues.| |
|housekeeper\_execute|Start the [housekeeping](/manual/web_interface/frontend_sections/administration/housekeeping) procedure.<br>Ignored if the housekeeping procedure is currently in progress.| |
|trigger\_housekeeper\_execute|Start the trigger housekeeping procedure.<br>Ignored if the trigger housekeeping procedure is currently in progress.<br>Until the trigger housekeeping procedure is started, problems caused by triggers that have since been deleted might still generate service problems and assign them to services. If your setup involves many service [status calculation rules](/manual/it_services/service_tree#service-configuration) based on frequently discovered/undiscovered triggers, consider increasing the frequency of the housekeeping procedure by adjusting the [`ProblemHousekeepingFrequency`](/manual/appendix/config/zabbix_server#problemhousekeepingfrequency) server configuration parameter.| |
|log\_level\_increase\[=<**target**>\]|Increase log level, affects all processes if target is not specified.<br>Not supported on *BSD* systems.|**process type** - All processes of specified type (e.g., poller)<br>See all [server process types](#server_process_types_and_threads).<br>**process type,N** - Process type and number (e.g., poller,3)<br>**pid** - Process identifier (1 to 65535). For larger values specify target as 'process type,N'.|
|log\_level\_decrease\[=<**target**>\]|Decrease log level, affects all processes if target is not specified.<br>Not supported on *BSD* systems.|^|
|prof\_enable\[=<**target**>\]|Enable profiling.<br>Affects all processes if target is not specified.<br>Enabled profiling provides details of all rwlocks/mutexes by function name.|**process type** - All processes of specified type (e.g. history syncer)<br>Supported process types as profiling targets: alerter, alert manager, availability manager, configuration syncer, discovery manager, escalator, history poller, history syncer, housekeeper, http poller, icmp pinger, ipmi manager, ipmi poller, java poller, lld manager, lld worker, odbc poller, poller, preprocessing manager, preprocessing worker, proxy poller, self-monitoring, service manager, snmp trapper, task manager, timer, trapper, unreachable poller, vmware collector<br>**process type,N** - Process type and number (e.g., history syncer,1)<br>**pid** - Process identifier (1 to 65535). For larger values specify target as 'process type,N'.<br>**scope** - `rwlock`, `mutex`, `processing` can be used with the process type and number (e.g., history syncer,1,processing) or all processes of type (e.g., history syncer,rwlock)|
|prof\_disable\[=<**target**>\]|Disable profiling.<br>Affects all processes if target is not specified.|**process type** - All processes of specified type (e.g. history syncer)<br>Supported process types as profiling targets: see `prof_enable`<br>**process type,N** - Process type and number (e.g., history syncer,1)<br>**pid** - Process identifier (1 to 65535). For larger values specify target as 'process type,N'.|

[comment]: # ({/8f2c24c1-a339702b})

[comment]: # ({bd45cfce-1cb7f51c})

Example of using runtime control to reload the server configuration cache:

```bash
zabbix_server -c /usr/local/etc/zabbix_server.conf -R config_cache_reload
```

Examples of using runtime control to reload the proxy configuration:

```bash
# Reload configuration of all proxies:
zabbix_server -R proxy_config_cache_reload
    
# Reload configuration of Proxy1 and Proxy2:
zabbix_server -R proxy_config_cache_reload=Proxy1,Proxy2
```

Examples of using runtime control to gather diagnostic information:

```bash
# Gather all available diagnostic information in the server log file:
zabbix_server -R diaginfo

# Gather history cache statistics in the server log file:
zabbix_server -R diaginfo=historycache
```

Example of using runtime control to reload the SNMP cache:

```bash
zabbix_server -R snmp_cache_reload
```

::: noteimportant
When an SNMPv3 interface is updated via the Zabbix UI, Zabbix will automatically reload the new SNMPv3 credentials for that interface in most cases; use `-R snmp_cache_reload` only if polling still fails after credential changes (for example, due to engineBoots/engineID inconsistencies or non-RFC devices), or when you need to force a global SNMP cache clear for troubleshooting.
:::

Example of using runtime control to trigger execution of housekeeper:

```bash
zabbix_server -c /usr/local/etc/zabbix_server.conf -R housekeeper_execute
```

Examples of using runtime control to change log level:

```bash
# Increase log level of all processes:
zabbix_server -c /usr/local/etc/zabbix_server.conf -R log_level_increase

# Increase log level of second poller process:
zabbix_server -c /usr/local/etc/zabbix_server.conf -R log_level_increase=poller,2

# Increase log level of process with PID 1234:
zabbix_server -c /usr/local/etc/zabbix_server.conf -R log_level_increase=1234

# Decrease log level of all http poller processes:
zabbix_server -c /usr/local/etc/zabbix_server.conf -R log_level_decrease="http poller"
```

Example of setting the HA failover delay to the minimum of 10 seconds:

```bash
zabbix_server -R ha_set_failover_delay=10s
```

[comment]: # ({/bd45cfce-1cb7f51c})

[comment]: # ({141af812-b4f10179})
##### Process user

Zabbix server is designed to run as a non-root user.
It will run as whatever non-root user it is started as.
So you can run server as any non-root user without any issues.

If you will try to run it as 'root', it will switch to a hardcoded 'zabbix' user, which must be [present](/manual/installation/install) on your system.
You can only run server as 'root' if you modify the 'AllowRoot' parameter in the server configuration file accordingly.

If Zabbix server and [agent](agent) are run on the same machine it is recommended to use a different user for running the server than for running the agent.
Otherwise, if both are run as the same user, the agent can access the server configuration file and any Admin level user in Zabbix can quite easily retrieve, for example, the database password.

[comment]: # ({/141af812-b4f10179})

[comment]: # ({c7d2d9ba-0a81f475})
##### Configuration file

See the [configuration file](/manual/appendix/config/zabbix_server) options for details on configuring zabbix\_server.

[comment]: # ({/c7d2d9ba-0a81f475})

[comment]: # ({5d50d9d1-49247ffc})
##### Start-up scripts

The scripts are used to automatically start/stop Zabbix processes during system's start-up/shutdown.
The scripts are located under directory misc/init.d.

[comment]: # ({/5d50d9d1-49247ffc})

[comment]: # ({65fc6618-9f05badb})
#### Server process types and threads

-   `agent poller` - asynchronous poller process for passive checks with a worker thread
-   `alert manager` - alert queue manager
-   `alert syncer` - alert DB writer
-   `alerter` - process for sending notifications
-   `availability manager` - process for host availability updates
-   `browser poller` - poller for browser item checks
-   `configuration syncer` - process for managing in-memory cache of configuration data
-   `configuration syncer worker` - process for resolving and synchronizing user macro values in item names
-   `connector manager` - manager process for connectors
-   `connector worker` - process for handling requests from the connector manager
-   `discovery manager` - manager process for discovery of devices
-   `discovery worker` - process for handling discovery tasks from the discovery manager
-   `escalator` - process for escalation of actions
-   `ha manager` - process for managing high availability
-   `history poller` - process for handling calculated checks requiring a database connection
-   `history syncer` - history DB writer
-   `housekeeper` - process for removing outdated data (item history and trends, user sessions, events, etc.), as well as data left behind by deleted objects
-   `http agent poller` - asynchronous poller process for HTTP checks with a worker thread
-   `http poller` - web monitoring poller
-   `icmp pinger` - poller for icmpping checks
-   `internal poller` - poller for internal checks
-   `ipmi manager` - IPMI poller manager
-   `ipmi poller` - poller for IPMI checks
-   `java poller` - poller for Java checks
-   `lld manager` - manager process of low-level discovery tasks
-   `lld worker` - worker process of low-level discovery tasks
-   `odbc poller` - poller for ODBC checks
-   `poller` - normal poller for passive checks
-   `preprocessing manager` - manager of preprocessing tasks with preprocessing worker threads
-   `preprocessing worker` - thread for data preprocessing
-   `proxy poller` - poller for passive proxies
-   `proxy group manager` - manager of proxy load balancing and high availability
-   `report manager`- manager of scheduled report generation tasks
-   `report writer` - process for generating scheduled reports
-   `self-monitoring` - process for collecting internal server statistics
-   `service manager` - process for managing services by receiving information about problems, problem tags, and problem recovery from history syncer, task manager, and alert manager
-   `snmp poller` - asynchronous poller process for SNMP checks with a worker thread (`walk[OID]` and `get[OID]` items only)
-   `snmp trapper` - trapper for SNMP traps
-   `task manager` - process for remote execution of tasks requested by other components (e.g., close problem, acknowledge problem, check item value now, remote command functionality)
-   `timer` - timer for processing maintenances
-   `trapper` - trapper for active checks, traps, proxy communication
-   `trigger housekeeper` - process for removing problems and events generated by triggers that have since been deleted
-   `unreachable poller` - poller for unreachable devices
-   `vmware collector` - VMware data collector responsible for data gathering from VMware services

The server log file can be used to observe these process types.

Since Zabbix 7.0.22, the server log file is created with read-write permissions for the file owner only. Additionally the file is readable by the owner group. All other permissions are denied.

Various types of Zabbix server processes can be monitored using the **zabbix\[process,<type>,<mode>,<state>\]** internal [item](/manual/config/items/itemtypes/internal).

[comment]: # ({/65fc6618-9f05badb})

[comment]: # ({56afbd4a-cdd68340})
#### Supported platforms

Due to the security requirements and mission-critical nature of server operation, UNIX is the only operating system that can consistently deliver the necessary performance, fault tolerance and resilience.
Zabbix operates on market leading versions.

Zabbix server is tested on the following platforms:

-   Linux
-   Solaris
-   AIX
-   HP-UX
-   Mac OS X
-   FreeBSD
-   OpenBSD
-   NetBSD
-   SCO Open Server

::: noteclassic
Zabbix may work on other Unix-like operating systems as well.
:::

[comment]: # ({/56afbd4a-cdd68340})

[comment]: # ({eef646bb-982e2546})
#### Locale

Note that the server requires a UTF-8 locale so that some textual items can be interpreted correctly.
Most modern Unix-like systems have a UTF-8 locale as default, however, there are some systems where that may need to be set specifically.

[comment]: # ({/eef646bb-982e2546})
