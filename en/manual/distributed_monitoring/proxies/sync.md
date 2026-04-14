[comment]: # ({9eea6187-e92d6298})
# 1 Synchronization of monitoring configuration

[comment]: # ({/9eea6187-e92d6298})

[comment]: # ({e92356a4-49859c37})
### Overview

This page provides details on the monitoring configuration update for the proxy, i.e. how changes made to the monitoring configuration on the server are synchronized to the proxy.

[comment]: # ({/e92356a4-49859c37})

[comment]: # ({bb4b4fe9-0a1602c8})

### Incremental update

The proxy configuration update is incremental. During a configuration sync only the modified entities are updated (thus, if no entities have been modified, nothing will be sent). This approach allows to save resources and set a smaller interval (almost instant) for the proxy configuration update. 

Proxy configuration changes are tracked using revision numbers. Only entities with revisions larger than the proxy configuration revision are included in configuration data sent to the proxy.

The entities for a configuration sync are as follows:

|Entity|Details|
|--|--------|
|*autoregistration tls data*|All autoregistration TLS data.|
|*expressions*|All expressions (regular expressions, expression tables).|
|*global configuration*|Global configuration defined in the 'config' table|
|*host*|All properties, interfaces, inventory, items, item preprocessing, item parameters, web scenarios of a host.|
|*host macros*|All macros defined on a host and all template IDs linked to it.|
|*proxy discovery rule*|Discovery rules and checks assigned to a proxy.|

That means:

-   If an item is changed on a **host**, all configuration of that host will be synced.
-   If a **regular expression** is changed, all regular expressions will be synced.

An exception are the host macros which are sent also if anything on the host has been changed.

The `-R config_cache_reload` command on the proxy will also initiate an incremental update.

Note that a full configuration sync will take place on a proxy start/restart, HA failover, if the session token has changed, or if the configuration update failed on the proxy, for example, if the connection was broken while receiving configuration data.

[comment]: # ({/bb4b4fe9-0a1602c8})

[comment]: # ({7b2e0cba-7636f8f7})

### Configuration parameters

The **ProxyConfigFrequency** parameter determines how often the proxy configuration is synced with the server (10 seconds by default).

Note that ProxyConfigFrequency is:

-    server parameter for passive proxies 
-    proxy parameter for active proxies

On active proxies ProxyConfigFrequency is a new parameter since Zabbix 6.4 and must be used instead of the now-deprecated ConfigFrequency.

::: noteimportant
If both ProxyConfigFrequency and ConfigFrequency are used, the proxy will log an error and terminate.
:::

[comment]: # ({/7b2e0cba-7636f8f7})

[comment]: # ({de7d29ed-0e2ceffb})
#### Calculation of queues during maintenance

::: noteimportant
The Zabbix proxy is not aware of maintenance periods; see [Calculation of queues during maintenance](/manual/maintenance#calculation-of-queues-during-maintenance) for details.
:::

[comment]: # ({/de7d29ed-0e2ceffb})
