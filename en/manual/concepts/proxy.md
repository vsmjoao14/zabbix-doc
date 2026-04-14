[comment]: # (tags: proxy)

[comment]: # ({f9458f4e-f9458f4e})
# 4 Proxy

[comment]: # ({/f9458f4e-f9458f4e})

[comment]: # ({598d8afb-05d8de8a})
#### Overview

Zabbix proxy is a process that may collect monitoring data from one or more monitored devices and send the information to the Zabbix server, essentially working on behalf of the server.
All collected data is buffered locally and then transferred to the Zabbix server the proxy belongs to.

Deploying a proxy is optional, but may be very beneficial to distribute the load of a single Zabbix server.
If only proxies collect data, processing on the server becomes less CPU and disk I/O hungry.

A Zabbix proxy is the ideal solution for centralized monitoring of remote locations, branches and networks with no local administrators.

Zabbix proxy requires a separate database.

::: noteimportant
Note that databases supported with Zabbix proxy are SQLite, MySQL and PostgreSQL.
Using Oracle is at your own risk and may contain some limitations as, for example, in [return values](/manual/discovery/low_level_discovery#overview) of low-level discovery rules.
:::

See also: [Using proxies in a distributed environment](/manual/distributed_monitoring/proxies)

[comment]: # ({/598d8afb-05d8de8a})

[comment]: # ({709824a5-709824a5})
#### Running proxy

[comment]: # ({/709824a5-709824a5})

[comment]: # ({70fd3646-a0a6c8d1})
##### If installed as package

Zabbix proxy runs as a daemon process.
The proxy can be started by executing:

```bash
systemctl start zabbix-proxy
```

This will work on most of GNU/Linux systems.
On other systems you may need to run:

```bash
/etc/init.d/zabbix-proxy start
```

Similarly, for stopping/restarting/viewing status of Zabbix proxy, use the following commands:

```bash
systemctl stop zabbix-proxy
systemctl restart zabbix-proxy
systemctl status zabbix-proxy
```

[comment]: # ({/70fd3646-a0a6c8d1})

[comment]: # ({f3b8b349-0b35181b})
##### Start up manually

If the above does not work you have to start it manually.
Find the path to the zabbix\_proxy binary and execute:

```bash
zabbix_proxy
```

You can use the following command-line parameters with Zabbix proxy:

```bash
-c --config <file>              path to the configuration file
-f --foreground                 run Zabbix proxy in foreground
-R --runtime-control <option>   perform administrative functions
-T --test-config                validate configuration file and exit
-h --help                       give this help
-V --version                    display version number
```

Examples of running Zabbix proxy with command-line parameters:

```bash
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf
zabbix_proxy --help
zabbix_proxy -V
```

[comment]: # ({/f3b8b349-0b35181b})

[comment]: # ({82409749-ee4dd6f0})
##### Runtime control

Runtime control options:

|Option|Description|Target|
|--|------|------|
|config\_cache\_reload|Reload configuration cache. Ignored if cache is being currently loaded.<br>Active Zabbix proxy will connect to the Zabbix server and request configuration data.<br>Passive Zabbix proxy will request configuration data from Zabbix server the next time when the server connects to the proxy.| |
|diaginfo\[=<**section**>\]|Gather diagnostic information in the proxy log file.|**historycache** - history cache statistics<br>**preprocessing** - preprocessing manager statistics<br>**locks** - list of mutexes (is empty on *BSD* systems)|
|snmp\_cache\_reload|Reload SNMP cache — clear SNMP engine properties (engine time, engine boots, engine id, credentials) for all hosts. Use to force a global cache clear when troubleshooting SNMP issues.| |
|housekeeper\_execute|Start the housekeeping procedure. Ignored if the housekeeping procedure is currently in progress.| |
|log\_level\_increase\[=<**target**>\]|Increase log level, affects all processes if target is not specified. <br>Not supported on *BSD* systems.|**process type** - All processes of specified type (e.g., poller)<br>See all [proxy process types](#proxy_process_types_and_threads).<br>**process type,N** - Process type and number (e.g., poller,3)<br>**pid** - Process identifier (1 to 65535). For larger values specify target as 'process type,N'.|
|log\_level\_decrease\[=<**target**>\]|Decrease log level, affects all processes if target is not specified.<br>Not supported on *BSD* systems.|^|
|prof\_enable\[=<**target**>\]|Enable profiling.<br>Affects all processes if target is not specified.<br>Enabled profiling provides details of all rwlocks/mutexes by function name.|**process type** - All processes of specified type (e.g., history syncer)<br>See all [proxy process types](#proxy_process_types_and_threads).<br>**process type,N** - Process type and number (e.g., history syncer,1)<br>**pid** - Process identifier (1 to 65535). For larger values specify target as 'process type,N'.<br>**scope** - `rwlock`, `mutex`, `processing` can be used with the process type and number (e.g., history syncer,1,processing) or all processes of type (e.g., history syncer,rwlock)|
|prof\_disable\[=<**target**>\]|Disable profiling.<br>Affects all processes if target is not specified.|**process type** - All processes of specified type (e.g., history syncer)<br>See all [proxy process types](#proxy_process_types_and_threads).<br>**process type,N** - Process type and number (e.g., history syncer,1)<br>**pid** - Process identifier (1 to 65535). For larger values specify target as 'process type,N'.|

Example of using runtime control to reload the proxy configuration cache:

```bash
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R config_cache_reload
```

Examples of using runtime control to gather diagnostic information:

```bash
# Gather all available diagnostic information in the proxy log file:
zabbix_proxy -R diaginfo

# Gather history cache statistics in the proxy log file:
zabbix_proxy -R diaginfo=historycache
```

Example of using runtime control to reload the SNMP cache:

```bash
zabbix_proxy -R snmp_cache_reload
```

::: noteimportant
When an SNMPv3 interface is updated via the Zabbix UI, Zabbix will automatically reload the new SNMPv3 credentials for that interface in most cases; use `-R snmp_cache_reload` only if polling still fails after credential changes (for example, due to engineBoots/engineID inconsistencies or non-RFC devices), or when you need to force a global SNMP cache clear for troubleshooting.
:::

Example of using runtime control to trigger execution of housekeeper:

```bash
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R housekeeper_execute
```

Examples of using runtime control to change log level:

```bash
# Increase log level of all processes:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_increase

# Increase log level of second poller process:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_increase=poller,2

# Increase log level of process with PID 1234:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_increase=1234

# Decrease log level of all http poller processes:
zabbix_proxy -c /usr/local/etc/zabbix_proxy.conf -R log_level_decrease="http poller"
```

[comment]: # ({/82409749-ee4dd6f0})

[comment]: # ({c9ac12ed-a9af55d3})
##### Process user

Zabbix proxy is designed to run as a non-root user.
It will run as whatever non-root user it is started as.
So you can run proxy as any non-root user without any issues.

If you will try to run it as 'root', it will switch to a hardcoded 'zabbix' user, which must be present on your system.
You can only run proxy as 'root' if you modify the 'AllowRoot' parameter in the proxy configuration file accordingly.

[comment]: # ({/c9ac12ed-a9af55d3})

[comment]: # ({99f1196b-441f5ec7})
##### Configuration file

See the [configuration file](/manual/appendix/config/zabbix_proxy) options for details on configuring zabbix\_proxy.

[comment]: # ({/99f1196b-441f5ec7})

[comment]: # ({7fdd05e8-2cd46511})
#### Proxy process types and threads

-   `agent poller` - asynchronous poller process for passive checks with a worker thread
-   `availability manager` - process for host availability updates
-   `browser poller` - poller for browser item checks
-   `configuration syncer` - process for managing in-memory cache of configuration data
-   `data sender` - proxy data sender
-   `discovery manager` - manager process for discovery of devices
-   `discovery worker` - process for handling discovery tasks from the discovery manager
-   `history syncer` - history DB writer
-   `housekeeper` - process for removing outdated item history
-   `http agent poller` - asynchronous poller process for HTTP checks with a worker thread
-   `http poller` - web monitoring poller
-   `icmp pinger` - poller for icmpping checks
-   `internal poller` - poller for internal checks
-   `ipmi manager` - IPMI poller manager
-   `ipmi poller` - poller for IPMI checks
-   `java poller` - poller for Java checks
-   `odbc poller` - poller for ODBC checks
-   `poller` - normal poller for passive checks
-   `preprocessing manager` - manager of preprocessing tasks with preprocessing worker threads
-   `preprocessing worker` - thread for data preprocessing
-   `self-monitoring` - process for collecting internal server statistics
-   `snmp poller` - asynchronous poller process for SNMP checks with a worker thread (`walk[OID]` and `get[OID]` items only)
-   `snmp trapper` - trapper for SNMP traps
-   `task manager` - process for remote execution of tasks requested by other components (e.g. close problem, acknowledge problem, check item value now, remote command functionality)
-   `trapper` - trapper for active checks, traps, proxy communication
-   `unreachable poller` - poller for unreachable devices
-   `vmware collector` - VMware data collector responsible for data gathering from VMware services

The proxy log file can be used to observe these process types.

Since Zabbix 7.0.22, the proxy log file is created with read-write permissions for the file owner only. Additionally the file is readable by the owner group. All other permissions are denied.

Various types of Zabbix proxy processes can be monitored using the **zabbix\[process,<type>,<mode>,<state>\]** internal [item](/manual/config/items/itemtypes/internal).

[comment]: # ({/7fdd05e8-2cd46511})

[comment]: # ({c34b44f3-087c822f})
#### Supported platforms

Zabbix proxy runs on the same list of [supported platforms](/manual/concepts/server#supported_platforms) as Zabbix server.

[comment]: # ({/c34b44f3-087c822f})

[comment]: # ({ab12b8a0-d86eb1a8})

#### Memory buffer

The memory buffer allows to store new data (item values, network discovery, host autoregistration) in the buffer and upload to Zabbix server without accessing the database.
The memory buffer has been introduced for the proxy since Zabbix 7.0.

In installations before Zabbix 7.0 the collected data was stored in the database before uploading to Zabbix server.
For these installations this remains the default behavior after upgrading to Zabbix 7.0.

For optimized performance, it is recommended to configure the use of  memory buffer on the proxy.
This is possible by modifying the value of [ProxyBufferMode](/manual/appendix/config/zabbix_proxy#proxybuffermode) from "disk" (hardcoded default for existing installations) to "hybrid" (recommended) or "memory".
It is also required to set the memory buffer size ([ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize) parameter).

In hybrid mode the buffer is protected from data loss by flushing unsent data to the database if the proxy is stopped, the buffer is full or data too old.
When all values have been flushed into database, the proxy goes back to using memory buffer.

In memory mode, the memory buffer will be used, however, there is no protection against data loss.
If the proxy is stopped, or the memory gets overfilled, the unsent data will be dropped.

The hybrid mode (ProxyBufferMode=hybrid) is applied to all new installations since Zabbix 7.0.

Additional parameters such as [ProxyMemoryBufferSize](/manual/appendix/config/zabbix_proxy#proxymemorybuffersize) and [ProxyMemoryBufferAge](/manual/appendix/config/zabbix_proxy#proxymemorybufferage) define the memory buffer size and the maximum age of data in the buffer, respectively.

*Note* that with conflicting configuration the proxy will print an error and fail to start, for example, if:
  
-   ProxyBufferMode is set to "hybrid" or "memory" and ProxyMemoryBufferSize is "0";
-   ProxyBufferMode is set to "hybrid" or "memory" and ProxyLocalBuffer is not "0".

[comment]: # ({/ab12b8a0-d86eb1a8})

[comment]: # ({b4e0a962-c703b792})
#### Locale

Note that the proxy requires a UTF-8 locale so that some textual items can be interpreted correctly.
Most modern Unix-like systems have a UTF-8 locale as default, however, there are some systems where that may need to be set specifically.

[comment]: # ({/b4e0a962-c703b792})

[comment]: # ({de7d29ed-6420ecbe})
#### Calculation of queues during maintenance

::: noteimportant
The Zabbix proxy is not aware of maintenance periods; see [Calculation of queues during maintenance](/manual/maintenance#calculation-of-queues-during-maintenance) for details.
:::

[comment]: # ({/de7d29ed-6420ecbe})
