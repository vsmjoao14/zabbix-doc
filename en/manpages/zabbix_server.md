[comment]: # ({5109cbf5-fdbd84bb})
# zabbix\_server

Section: Maintenance Commands (8)\
Updated: 2020-09-04\
[Index](#index) [Return to Main Contents](/manpages)

------------------------------------------------------------------------

[ ]{#lbAB}

[comment]: # ({/5109cbf5-fdbd84bb})

[comment]: # ({1090a00e-1090a00e})
## NAME

zabbix\_server - Zabbix server daemon [ ]{#lbAC}

[comment]: # ({/1090a00e-1090a00e})

[comment]: # ({efe335ab-2a5507db})
## SYNOPSIS

**zabbix\_server** \[**-c** *config-file*\]\
**zabbix\_server** \[**-c** *config-file*\] **-R** *runtime-option*\
**zabbix\_server** \[**-c** *config-file*\] **-T**\
**zabbix\_server -h**\
**zabbix\_server -V** [ ]{#lbAD}

[comment]: # ({/efe335ab-2a5507db})

[comment]: # ({f39aa640-f39aa640})
## DESCRIPTION

**zabbix\_server** is the core daemon of Zabbix software. [ ]{#lbAE}

[comment]: # ({/f39aa640-f39aa640})

[comment]: # ({4a33d6ce-455125db})
## OPTIONS

**-c**, **--config** *config-file*  
Use the alternate *config-file* instead of the default one.

**-f**, **--foreground**  
Run Zabbix server in foreground.

**-R**, **--runtime-control** *runtime-option*  
Perform administrative functions according to *runtime-option*.

**-T**, **--test-config**  
Validate configuration file and exit.

**-h**, **--help**  
Display this help and exit.

**-V**, **--version**  
Output version information and exit.


Examples of running Zabbix server with command line parameters:
```yaml
zabbix_server -c /usr/local/etc/zabbix_server.conf
zabbix_server --help
zabbix_server -V
```

[ ]{#lbAF}

[comment]: # ({/4a33d6ce-455125db})

[comment]: # ({5f25d96e-d7d7f728})

##### RUNTIME CONTROL  
Runtime control options:
  
**config\_cache\_reload**  
Reload configuration cache. Ignored if cache is being currently loaded.
Default configuration file (unless **-c** option is specified) will be
used to find PID file and signal will be sent to process, listed in PID
file.

**snmp\_cache\_reload**  
Reload SNMP cache, clear the SNMP properties (engine time, engine boots, engine id, credentials) for all hosts.

**housekeeper\_execute**  
Execute the housekeeper. Ignored if housekeeper is being currently
executed.

**trigger_housekeeper\_execute**  
Execute the trigger housekeeper (remove problems for deleted triggers). Ignored if trigger housekeeper for services is being currently executed.
  
**diaginfo**\[=*section*\]  
Log internal diagnostic information of the specified section. Section
can be *historycache*, *preprocessing*, *alerting*, *lld*, *valuecache*, *locks*, and *connector*.
By default diagnostic information of all sections is logged.

**ha_status**  
Log high availability (HA) cluster status.

[comment]: # ({/5f25d96e-d7d7f728})

[comment]: # ({42778f37-800a1525})

**ha\_remove\_node**\[=*target*\]  
Remove the high availability (HA) node specified by its name or ID.
Note that active/standby nodes cannot be removed.

**ha\_set\_failover\_delay**\[=*delay*\]  
Set high availability (HA) failover delay.
Time suffixes are supported, e.g. 10s, 1m.

**proxy\_config\_cache\_reload**\[=*target*\]
Reload proxy configuration cache.

**secrets\_reload**  
Reload secrets from Vault.

**service\_cache\_reload**  
Reload the service manager cache.

**prof\_enable**\[=*target*\]  
Enable profiling.
Affects all processes if target is not specified.
Enabled profiling provides details of all rwlocks/mutexes by function name.

**prof\_disable**\[=*target*\]  
Disable profiling.
Affects all processes if target is not specified.
  
**log\_level\_increase**\[=*target*\]  
Increase log level, affects all processes if target is not specified

  
**log\_level\_decrease**\[=*target*\]  
Decrease log level, affects all processes if target is not specified

[ ]{#lbAG}

[comment]: # ({/42778f37-800a1525})

[comment]: # ({d3af0cdb-858c64d1})
### 


Log level control targets

  
*process-type*  
All processes of specified type (alerter, alert manager, availability manager, browser poller, 
configuration syncer, configuration syncer worker, connector manager, connector worker, discovery manager, escalator, ha manager, history poller, history syncer,
housekeeper, http poller, icmp pinger, internal poller, ipmi manager, ipmi poller,
java poller, odbc poller, poller, agent poller, http agent poller, snmp poller, preprocessing manager,
proxy group manager, proxy poller, self-monitoring, service manager, snmp trapper,
task manager, timer, trapper, unreachable poller, vmware collector)

  
*process-type,N*  
Process type and number (e.g., poller,3)

  
*pid*  
Process identifier, up to 65535. For larger values specify target as
"process-type,N"


Profiling control targets

  
*process-type*  
All processes of specified type (alerter, alert manager, availability manager, browser poller, 
configuration syncer, configuration syncer worker, connector manager, connector worker, discovery manager, escalator, ha manager, history poller, history syncer,
housekeeper, http poller, icmp pinger, internal poller, ipmi manager, ipmi poller,
java poller, odbc poller, poller, agent poller, http agent poller, snmp poller, preprocessing manager,
proxy group manager, proxy poller, self-monitoring, service manager, snmp trapper,
task manager, timer, trapper, unreachable poller, vmware collector)

  
*process-type,N*  
Process type and number (e.g., history syncer,1)

  
*pid*  
Process identifier, up to 65535. For larger values specify target as
"process-type,N"

  
*scope*  
Profiling scope (rwlock, mutex, processing) can be used with process type (e.g., history syncer,1,processing)


[ ]{#lbAH}

[comment]: # ({/d3af0cdb-858c64d1})

[comment]: # ({00ee0d1e-00ee0d1e})
## FILES

*/usr/local/etc/zabbix\_server.conf*  
Default location of Zabbix server configuration file (if not modified
during compile time).

[ ]{#lbAI}

[comment]: # ({/00ee0d1e-00ee0d1e})

[comment]: # ({d095490c-d095490c})
## SEE ALSO

Documentation <https://www.zabbix.com/manuals>

**[zabbix\_agentd](zabbix_agentd)**(8),
**[zabbix\_get](zabbix_get)**(1), **[zabbix\_proxy](zabbix_proxy)**(8),
**[zabbix\_sender](zabbix_sender)**(1), **[zabbix\_js](zabbix_js)**(1),
**[zabbix\_agent2](zabbix_agent2)**(8) [ ]{#lbAJ}

[comment]: # ({/d095490c-d095490c})

[comment]: # ({bc3132a4-b105a0f1})
## Index

[NAME](#lbAB)

[SYNOPSIS](#lbAC)

[DESCRIPTION](#lbAD)

[OPTIONS](#lbAE)

[](#lbAF)

[](#lbAG)

  

[FILES](#lbAH)

[SEE ALSO](#lbAI)

[AUTHOR](#lbAJ)

------------------------------------------------------------------------

This document was created on: 16:12:14 GMT, September 04, 2020

[comment]: # ({/bc3132a4-b105a0f1})
