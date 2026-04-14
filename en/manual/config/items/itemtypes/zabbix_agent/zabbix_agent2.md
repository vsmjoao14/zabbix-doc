[comment]: # attributes: notoc

[comment]: # (terms: ceph.df.details, ceph.osd.stats, ceph.osd.discovery, ceph.osd.dump, ceph.ping, ceph.pool.discovery, ceph.status, docker.container_info, docker.container_stats, docker.containers, docker.containers.discovery, docker.data_usage, docker.images, docker.images.discovery, docker.info, docker.ping, ember.get, memcached.ping, memcached.stats, mongodb.collection.stats, mongodb.collections.discovery, mongodb.collections.usage, mongodb.connpool.stats, mongodb.db.stats, mongodb.db.discovery, mongodb.jumbo_chunks.count, mongodb.oplog.stats, mongodb.ping, mongodb.rs.config, mongodb.rs.status, mongodb.server.status, mongodb.sh.discovery, mongodb.version, mqtt.get, mssql.availability.group.get, mssql.custom.query, mssql.db.get, mssql.job.status.get, mssql.last.backup.get, mssql.local.db.get, mssql.mirroring.get, mssql.nonlocal.db.get, mssql.perfcounter.get, mssql.ping, mssql.quorum.get, mssql.quorum.member.get, mssql.replica.get, mssql.version, mysql.custom.query, mysql.db.discovery, mysql.db.size, mysql.get_status_variables, mysql.ping, mysql.replication.discovery, mysql.replication.get_slave_status, mysql.version, net.dns.get, oracle.diskgroups.stats, oracle.diskgroups.discovery, oracle.archive.info, oracle.cdb.info, oracle.custom.query, oracle.datafiles.stats, oracle.db.discovery, oracle.fra.stats, oracle.instance.info, oracle.pdb.info, oracle.pdb.discovery, oracle.pga.stats, oracle.ping, oracle.proc.stats, oracle.redolog.info, oracle.sga.stats, oracle.sessions.stats, oracle.sys.metrics, oracle.sys.params, oracle.ts.stats, oracle.ts.discovery, oracle.user.info, oracle.version, pgsql.autovacuum.count, pgsql.archive, pgsql.bgwriter, pgsql.cache.hit, pgsql.connections, pgsql.dbstat, pgsql.dbstat.sum, pgsql.db.age, pgsql.db.bloating_tables, pgsql.db.discovery, pgsql.db.size, pgsql.locks, pgsql.oldest.xid, pgsql.ping, pgsql.replication.count, pgsql.replication.recovery_role, pgsql.replication.status, pgsql.replication_lag.b, pgsql.replication_lag.sec, pgsql.uptime, pgsql.version, pgsql.wal.stat, redis.config, redis.info, redis.ping, redis.slowlog.count, smart.attribute.discovery, smart.disk.discovery, smart.disk.get, systemd.unit.get, systemd.unit.info, systemd.unit.discovery, web.certificate.get )

[comment]: # ({7a29bf66-871f8735})
# 1 Zabbix agent 2

[comment]: # ({/7a29bf66-871f8735})

[comment]: # ({db3ceda2-3728d5da})

Zabbix agent 2 supports all item keys supported for Zabbix agent on [Unix](/manual/config/items/itemtypes/zabbix_agent) and [Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys).
This page provides details on the additional item keys, which you can use with Zabbix agent 2 only, grouped by the plugin they belong to.

The item keys are listed without parameters and additional information.
Click on the item key to see the full details.

|Item key|Description|Plugin|
|--|-------|-|
|[ceph.df.details](#ceph.df.details)|The cluster's data usage and distribution among pools.|Ceph|
|[ceph.osd.stats](#ceph.osd.stats)|Aggregated and per OSD statistics.|^|
|[ceph.osd.discovery](#ceph.osd.discovery)|The list of discovered OSDs.|^|
|[ceph.osd.dump](#ceph.osd.dump)|The usage thresholds and statuses of OSDs.|^|
|[ceph.ping](#ceph.ping)|Tests whether a connection to Ceph can be established.|^|
|[ceph.pool.discovery](#ceph.pool.discovery)|The list of discovered pools.|^|
|[ceph.status](#ceph.status)|The overall cluster's status.|^|
|[docker.container_info](#docker.container.info)|Low-level information about a container.|Docker|
|[docker.container_stats](#docker.container.stats)|The container resource usage statistics.|^|
|[docker.containers](#docker.containers)|Returns the list of containers.|^|
|[docker.containers.discovery](#docker.containers.discovery)|Returns the list of containers. Used for low-level discovery.|^|
|[docker.data.usage](#docker.data.usage)|Information about the current data usage.|^|
|[docker.images](#docker.images)|Returns the list of images.|^|
|[docker.images.discovery](#docker.images.discovery)|Returns the list of images. Used for low-level discovery.|^|
|[docker.info](#docker.info)|The system information.|^|
|[docker.ping](#docker.ping)|Test if the Docker daemon is alive or not.|^|
|[ember.get](#ember.get)|Returns the result of the required device.|Ember+|
|[memcached.ping](#memcached.ping)|Test if a connection is alive or not.|Memcached|
|[memcached.stats](#memcached.stats)|Gets the output of the STATS command.|^|
|[mongodb.collection.stats](#mongodb.collection.stats)|Returns a variety of storage statistics for a given collection.|MongoDB|
|[mongodb.collections.discovery](#mongodb.collections.discovery)|Returns a list of discovered collections.|^|
|[mongodb.collections.usage](#mongodb.collections.usage)|Returns the usage statistics for collections.|^|
|[mongodb.connpool.stats](#mongodb.connpool.stats)|Returns information regarding the open outgoing connections from the current database instance to other members of the sharded cluster or replica set.|^|
|[mongodb.db.stats](#mongodb.db.stats)|Returns the statistics reflecting a given database system state.|^|
|[mongodb.db.discovery](#mongodb.db.discovery)|Returns a list of discovered databases.|^|
|[mongodb.jumbo_chunks.count](#mongodb.jumbo.chunks.count)|Returns the count of jumbo chunks.|^|
|[mongodb.oplog.stats](#mongodb.oplog.stats)|Returns the status of the replica set, using data polled from the oplog.|^|
|[mongodb.ping](#mongodb.ping)|Test if a connection is alive or not.|^|
|[mongodb.rs.config](#mongodb.rs.config)|Returns the current configuration of the replica set.|^|
|[mongodb.rs.status](#mongodb.rs.status)|Returns the replica set status from the point of view of the member where the method is run.|^|
|[mongodb.server.status](#mongodb.server.status)|Returns the database state.|^|
|[mongodb.sh.discovery](#mongodb.sh.discovery)|Returns the list of discovered shards present in the cluster.|^|
|[mongodb.version](#mongodb.version)|Returns the database server version.|^|
|[mqtt.get](#mqtt.get)|Subscribes to a specific topic or topics (with wildcards) of the provided broker and waits for publications.|MQTT|
|[mssql.availability.group.get](#mssql-availability-groups)|Returns availability groups.|MSSQL|
|[mssql.custom.query](#mssql-custom-query)|Returns the result of a custom query.|^|
|[mssql.db.get](#mssql-db)|Returns all available MSSQL databases.|^|
|[mssql.job.status.get](#mssql-job-status)|Returns the status of jobs.|^|
|[mssql.last.backup.get](#mssql-last-backup)|Returns the last backup time for all databases.|^|
|[mssql.local.db.get](#mssql-local-db)|Returns databases that are participating in an Always On availability group and replica (primary or secondary) and are located on the server that the connection was established to.|^|
|[mssql.mirroring.get](#mssql-mirroring)|Returns mirroring info.|^|
|[mssql.nonlocal.db.get](#mssql-nonlocal-db)|Returns databases that are participating in an Always On availability group and replica (primary or secondary) located on other servers (the database is not local to the SQL Server instance that the connection was established to).|^|
|[mssql.perfcounter.get](#mssql-perfcounter)|Returns the performance counters.|^|
|[mssql.ping](#mssql-ping)|Test if a connection is alive or not.|^|
|[mssql.quorum.get](#mssql-quorum)|Returns the quorum info.|^|
|[mssql.quorum.member.get](#mssql-quorum-member)|Returns the quorum members.|^|
|[mssql.replica.get](#mssql-replica)|Returns the replicas.|^|
|[mssql.version](#mssql-version)|Returns the MSSQL version.|^|
|[mysql.custom.query](#mysql.custom.query)|Returns the result of a custom query.|MySQL|
|[mysql.db.discovery](#mysql.db.discovery)|Returns the list of MySQL databases.|^|
|[mysql.db.size](#mysql.db.size)|The database size in bytes.|^|
|[mysql.get_status_variables](#mysql.get.status.variables)|Values of the global status variables.|^|
|[mysql.ping](#mysql.ping)|Test if a connection is alive or not.|^|
|[mysql.replication.discovery](#mysql.replication.discovery)|Returns the list of MySQL replications.|^|
|[mysql.replication.get_slave_status](#mysql.replication.get.slave.status)|The replication status.|^|
|[mysql.version](#mysql.version)|The MySQL version.|^|
|[net.dns.get](#net.dns.get)|Performs a DNS query and returns detailed DNS record information.|Network|
|[oracle.diskgroups.stats](#oracle.diskgroups.stats)|Returns the Automatic Storage Management (ASM) disk groups statistics.|Oracle|
|[oracle.diskgroups.discovery](#oracle.diskgroups.discovery)|Returns the list of ASM disk groups.|^|
|[oracle.archive.info](#oracle.archive.info)|The archive logs statistics.|^|
|[oracle.cdb.info](#oracle.cdb.info)|The Container Databases (CDBs) information.|^|
|[oracle.custom.query](#oracle.custom.query)|The result of a custom query.|^|
|[oracle.datafiles.stats](#oracle.datafiles.stats)|Returns the data files statistics.|^|
|[oracle.db.discovery](#oracle.db.discovery)|Returns the list of databases.|^|
|[oracle.fra.stats](#oracle.fra.stats)|Returns the Fast Recovery Area (FRA) statistics.|^|
|[oracle.instance.info](#oracle.instance.info)|The instance statistics.|^|
|[oracle.pdb.info](#oracle.pdb.info)|The Pluggable Databases (PDBs) information.|^|
|[oracle.pdb.discovery](#oracle.pdb.discovery)|Returns the list of PDBs.|^|
|[oracle.pga.stats](#oracle.pga.stats)|Returns the Program Global Area (PGA) statistics.|^|
|[oracle.ping](#oracle.ping)|Test whether a connection to Oracle can be established.|^|
|[oracle.proc.stats](#oracle.proc.stats)|Returns the processes statistics.|^|
|[oracle.redolog.info](#oracle.redolog.info)|The log file information from the control file.|^|
|[oracle.sga.stats](#oracle.sga.stats)|Returns the System Global Area (SGA) statistics.|^|
|[oracle.sessions.stats](#oracle.sessions.stats)|Returns the sessions statistics.|^|
|[oracle.sys.metrics](#oracle.sys.metrics)|Returns a set of system metric values.|^|
|[oracle.sys.params](#oracle.sys.params)|Returns a set of system parameter values.|^|
|[oracle.ts.stats](#oracle.ts.stats)|Returns the tablespaces statistics.|^|
|[oracle.ts.discovery](#oracle.ts.discovery)|Returns a list of tablespaces.|^|
|[oracle.user.info](#oracle.user.info)|Returns Oracle user information.|^|
|[oracle.version](#oracle.version)|Returns the database server version.|^|
|[pgsql.autovacuum.count](#pgsql.autovacuum.count)|The number of autovacuum workers.|PostgreSQL|
|[pgsql.archive](#pgsql.archive)|The information about archived files.|^|
|[pgsql.bgwriter](#pgsql.bgwriter)|The combined number of checkpoints for the database cluster, broken down by checkpoint type.|^|
|[pgsql.cache.hit](#pgsql.cache.hit)|The PostgreSQL buffer cache hit rate.|^|
|[pgsql.connections](#pgsql.connections)|Returns connections by type.|^|
|[pgsql.custom.query](#pgsql.custom.query)|Returns the result of a custom query.|^|
|[pgsql.db.age](#pgsql.db.age)|The age of the oldest FrozenXID of the database.|^|
|[pgsql.db.bloating_tables](#pgsql.db.bloating.tables)|The number of bloating tables per database.|^|
|[pgsql.db.discovery](#pgsql.db.discovery)|The list of PostgreSQL databases.|^|
|[pgsql.db.size](#pgsql.db.size)|The database size in bytes.|^|
|[pgsql.dbstat](#pgsql.dbstat)|Collects the statistics per database.|^|
|[pgsql.dbstat.sum](#pgsql.dbstat.sum)|The summarized data for all databases in a cluster.|^|
|[pgsql.locks](#pgsql.locks)|The information about granted locks per database.|^|
|[pgsql.oldest.xid](#pgsql.oldest.xid)|The age of the oldest XID.|^|
|[pgsql.ping](#pgsql.ping)|Test if a connection is alive or not.|^|
|[pgsql.queries](#pgsql.queries)|Query metrics by execution time.|^|
|[pgsql.replication.count](#pgsql.replication.count)|The number of standby servers.|^|
|[pgsql.replication.process](#pgsql.replication.process)|The flush lag, write lag and replay lag per each sender process.|^|
|[pgsql.replication.process.discovery](#pgsql.replication.process.discovery)|The replication process name discovery.|^|
|[pgsql.replication.recovery_role](#pgsql.replication.recovery.role)|The recovery status.|^|
|[pgsql.replication.status](#pgsql.replication.status)|The status of replication.|^|
|[pgsql.replication_lag.b](#pgsql.replication.lag.b)|The replication lag in bytes.|^|
|[pgsql.replication_lag.sec](#pgsql.replication.lag.sec)|The replication lag in seconds.|^|
|[pgsql.uptime](#pgsql.uptime)|The PostgreSQL uptime in milliseconds.|^|
|[pgsql.version](#pgsql.version)|Returns PostgreSQL version.|^|
|[pgsql.wal.stat](#pgsql.wal.stat)|The WAL statistics.|^|
|[redis.config](#redis.config)|Gets the configuration parameters of a Redis instance that match the pattern.|Redis|
|[redis.info](#redis.info)|Gets the output of the INFO command.|^|
|[redis.ping](#redis.ping)|Test if a connection is alive or not.|^|
|[redis.slowlog.count](#redis.slowlog.count)|The number of slow log entries since Redis was started.|^|
|[smart.attribute.discovery](#smart.attribute.discovery)|Returns a list of S.M.A.R.T. device attributes.|S.M.A.R.T.|
|[smart.disk.discovery](#smart.disk.discovery)|Returns a list of S.M.A.R.T. devices.|^|
|[smart.disk.get](#smart.disk.get)|Returns all available properties of S.M.A.R.T. devices.|^|
|[systemd.unit.get](#systemd.unit.get)|Returns all properties of a systemd unit.|Systemd|
|[systemd.unit.info](#systemd.unit.info)|Systemd unit information.|^|
|[systemd.unit.discovery](#systemd.unit.discovery)|The list of systemd units and their details.|^|
|[web.certificate.get](#web.certificate.get)|Validates the certificates and returns certificate details.|Web certificates|

See also:

-   [Built-in plugins](/manual/extensions/plugins#built-in-plugins)
-   [Loadable plugins](/manual/extensions/plugins#loadable-plugins)

[comment]: # ({/db3ceda2-3728d5da})

[comment]: # ({dc120678-3077d649})
### Item key details

Parameters without angle brackets are mandatory.
Parameters marked with angle brackets **<** **>** are optional.

[comment]: # ({/dc120678-3077d649})

[comment]: # ({c0531c34-e443ac84})

##### ceph.df.details[connString,<user>,<apikey>] {#ceph.df.details}

<br>
The cluster’s data usage and distribution among pools.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/c0531c34-e443ac84})

[comment]: # ({35504811-8b08b33c})

##### ceph.osd.stats[connString,<user>,<apikey>] {#ceph.osd.stats}

<br>
Aggregated and per OSD statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/35504811-8b08b33c})

[comment]: # ({b0e11d48-07bfdcb6})

##### ceph.osd.discovery[connString,<user>,<apikey>] {#ceph.osd.discovery}

<br>
The list of discovered OSDs.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/b0e11d48-07bfdcb6})

[comment]: # ({a1fec239-236454b9})

##### ceph.osd.dump[connString,<user>,<apikey>] {#ceph.osd.dump}

<br>
The usage thresholds and statuses of OSDs.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/a1fec239-236454b9})

[comment]: # ({07aea781-04750a8f})

##### ceph.ping[connString,<user>,<apikey>] {#ceph.ping}

<br>
Tests whether a connection to Ceph can be established.<br>
Return value: *0* - connection is broken (if there is any error presented including AUTH and configuration issues); *1* - connection is successful.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/07aea781-04750a8f})

[comment]: # ({77065742-5930838a})

##### ceph.pool.discovery[connString,<user>,<apikey>] {#ceph.pool.discovery}

<br>
The list of discovered pools.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/77065742-5930838a})

[comment]: # ({57e02fe0-d2e29bd4})

##### ceph.status[connString,<user>,<apikey>] {#ceph.status}

<br>
The overall cluster's status.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, apikey** - the user name and API key for connecting to Ceph.<br>

[comment]: # ({/57e02fe0-d2e29bd4})

[comment]: # ({0c7c0596-0f9ad2d9})

##### docker.container_info[<ID>,<info>] {#docker.container.info}

<br>
Low-level information about a container.<br>
Return value: The output of the [ContainerInspect](https://docs.docker.com/engine/api/v1.28/#operation/ContainerInspect) API call serialized as JSON.

Parameters:

-   **ID** - the ID or name of the container;<br>
-   **info** - the amount of information returned.
Supported values: *short* (default) or *full*.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/0c7c0596-0f9ad2d9})

[comment]: # ({8660cae8-9e9006b3})

##### docker.container_stats[<ID>] {#docker.container.stats}

<br>
The container resource usage statistics.<br>
Return value: The output of the [ContainerStats](https://docs.docker.com/engine/api/v1.28/#operation/ContainerStats) API call and CPU usage percentage serialized as JSON.

Parameter:

-   **ID** - the ID or name of the container.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/8660cae8-9e9006b3})

[comment]: # ({1aa135d2-30610c8f})

##### docker.containers {#docker.containers}

<br>
The list of containers.<br>
Return value: The output of the [ContainerList](https://docs.docker.com/engine/api/v1.28/#operation/ContainerList) API call serialized as JSON.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/1aa135d2-30610c8f})

[comment]: # ({08d667eb-39cceff0})

##### docker.containers.discovery[<options>] {#docker.containers.discovery}

<br>
Returns the list of containers.
Used for [low-level discovery](/manual/discovery/low_level_discovery/).<br>
Return value: *JSON object*.

Parameter:

-   **options** - specify whether all or only running containers should be discovered.
Supported values: *true* - return all containers; *false* - return only running containers (default).

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/08d667eb-39cceff0})

[comment]: # ({0e079948-7a99eb4b})

##### docker.data.usage {#docker.data.usage}

<br>
Information about the current data usage.<br>
Return value: The output of the [SystemDataUsage](https://docs.docker.com/engine/api/v1.28/#operation/SystemDataUsage) API call serialized as JSON.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/0e079948-7a99eb4b})

[comment]: # ({051ee3d4-6c71011c})

##### docker.images {#docker.images}

<br>
Returns the list of images.<br>
Return value: The output of the [ImageList](https://docs.docker.com/engine/api/v1.28/#operation/ImageList) API call serialized as JSON.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/051ee3d4-6c71011c})

[comment]: # ({94a965a7-1c03f201})

##### docker.images.discovery {#docker.images.discovery}

<br>
Returns the list of images.
Used for [low-level discovery](/manual/discovery/low_level_discovery/).<br>
Return value: *JSON object*.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/94a965a7-1c03f201})

[comment]: # ({b067b5fe-d549fed5})

##### docker.info {#docker.info}

<br>
The system information.<br>
Return value: The output of the [SystemInfo](https://docs.docker.com/engine/api/v1.28/#operation/SystemInfo) API call serialized as JSON.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/b067b5fe-d549fed5})

[comment]: # ({0c7a4baa-e8a64d82})

##### docker.ping {#docker.ping}

<br>
Test if the Docker daemon is alive or not.<br>
Return value: *1* - the connection is alive; *0* - the connection is broken.

The Agent 2 user ('zabbix') must be added to the 'docker' [group](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) for sufficient privileges.
Otherwise the check will fail.

[comment]: # ({/0c7a4baa-e8a64d82})

[comment]: # ({c10d6d06-96264c65})

##### ember.get[<uri>,<path>] {#ember.get}

<br>
Returns the result of the required device.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - Ember+ device URI.
Default: 127.0.0.1:9998;<br>
-   **path** - OID path to device.
Empty by default, returns root collection data.<br>

[comment]: # ({/c10d6d06-96264c65})

[comment]: # ({7849bde9-d4eb298e})

##### memcached.ping[connString,<user>,<password>] {#memcached.ping}

<br>
Test if a connection is alive or not.<br>
Return value: *1* - the connection is alive; *0* - the connection is broken (if there is any error presented including AUTH and configuration issues).

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the Memcached login credentials.<br>

[comment]: # ({/7849bde9-d4eb298e})

[comment]: # ({52d1a7a8-ceb374d4})

##### memcached.stats[connString,<user>,<password>,<type>] {#memcached.stats}

<br>
Gets the output of the STATS command.<br>
Return value: *JSON* - the output is serialized as JSON.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the Memcached login credentials;<br>
-   **type** - stat type to be returned: *items*, *sizes*, *slabs* or *settings* (empty by default, returns general statistics).

[comment]: # ({/52d1a7a8-ceb374d4})

[comment]: # ({96758cfd-ba10c6a3})

##### mongodb.collection.stats[connString,<user>,<password>,<database>,collection] {#mongodb.collection.stats}

<br>
Returns a variety of storage statistics for a given collection.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials;<br>
-   **database** - the database name (default: admin);<br>
-   **collection** - the collection name.

[comment]: # ({/96758cfd-ba10c6a3})

[comment]: # ({cd6b8821-d3f908ab})

##### mongodb.collections.discovery[connString,<user>,<password>] {#mongodb.collections.discovery}

<br>
Returns a list of discovered collections.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/cd6b8821-d3f908ab})

[comment]: # ({f403e136-d9af9de6})

##### mongodb.collections.usage[connString,<user>,<password>] {#mongodb.collections.usage}

<br>
Returns the usage statistics for collections.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/f403e136-d9af9de6})

[comment]: # ({35a0f44c-20da93d0})

##### mongodb.connpool.stats[connString,<user>,<password>] {#mongodb.connpool.stats}

<br>
Returns information regarding the open outgoing connections from the current database instance to other members of the sharded cluster or replica set.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.

[comment]: # ({/35a0f44c-20da93d0})

[comment]: # ({15d8595f-52b800b7})

##### mongodb.db.stats[connString,<user>,<password>,<database>] {#mongodb.db.stats}

<br>
Returns the statistics reflecting a given database system state.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials;<br>
-   **database** - the database name (default: admin).<br>

[comment]: # ({/15d8595f-52b800b7})

[comment]: # ({3cafe4a6-e12a4df1})

##### mongodb.db.discovery[connString,<user>,<password>] {#mongodb.db.discovery}

<br>
Returns a list of discovered databases.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/3cafe4a6-e12a4df1})

[comment]: # ({9d00bcc9-2d0db89c})

##### mongodb.jumbo_chunks.count[connString,<user>,<password>] {#mongodb.jumbo.chunks.count}

<br>
Returns the count of jumbo chunks.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/9d00bcc9-2d0db89c})

[comment]: # ({f8da8fd1-5bb28367})

##### mongodb.oplog.stats[connString,<user>,<password>] {#mongodb.oplog.stats}

<br>
Returns the status of the replica set, using data polled from the oplog.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/f8da8fd1-5bb28367})

[comment]: # ({f43ecfdd-57fd60cc})

##### mongodb.ping[connString,<user>,<password>] {#mongodb.ping}

<br>
Test if a connection is alive or not.<br>
Return value: *1* - the connection is alive; *0* - the connection is broken (if there is any error presented including AUTH and configuration issues).

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/f43ecfdd-57fd60cc})

[comment]: # ({0f7e3c66-7bd73d75})

##### mongodb.rs.config[connString,<user>,<password>] {#mongodb.rs.config}

<br>
Returns the current configuration of the replica set.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/0f7e3c66-7bd73d75})

[comment]: # ({ab923404-fbfe0a2b})

##### mongodb.rs.status[connString,<user>,<password>] {#mongodb.rs.status}

<br>
Returns the replica set status from the point of view of the member where the method is run.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/ab923404-fbfe0a2b})

[comment]: # ({263d5f42-df1e29bd})

##### mongodb.server.status[connString,<user>,<password>] {#mongodb.server.status}

<br>
Returns the database state.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/263d5f42-df1e29bd})

[comment]: # ({1ffbe870-989959f8})

##### mongodb.sh.discovery[connString,<user>,<password>] {#mongodb.sh.discovery}

<br>
Returns the list of discovered shards present in the cluster.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/1ffbe870-989959f8})

[comment]: # ({3b5f81c6-28a9c65c})
##### mongodb.version[connString,<user>,<password>] {#mongodb.version}

<br>
Returns the database server version.<br>
Return value: *String*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MongoDB login credentials.<br>

[comment]: # ({/3b5f81c6-28a9c65c})

[comment]: # ({b367870a-d1bb976a})

##### mqtt.get[<broker url>,topic,<user>,<password>] {#mqtt.get}

<br>
Subscribes to a specific topic or topics (with wildcards) of the provided broker and waits for publications.<br>
Return value: Depending on topic content.
If wildcards are used, returns topic content as JSON.

Parameters:

-   **broker url** - the MQTT broker URL in the format `protocol://host:port` without query parameters (supported protocols: `tcp`, `ssl`, `ws`).
If no value is specified, the agent will use `tcp://localhost:1883`.
If a protocol or port are omitted, default protocol (`tcp`) or port (`1883`) will be used; <br>
-   **topic** - the MQTT topic (mandatory).
Wildcards (+,\#) are supported;<br>
-   **user, password** - the authentication credentials (if required).<br>

Comments:

-   The item must be configured as an [active check](/manual/appendix/items/activepassive#active_checks) ('Zabbix agent (active)' item type);
-   TLS encryption certificates can be used by saving them into a default location (e.g. `/etc/ssl/certs/` directory for Ubuntu).
For TLS, use the `tls://` scheme.

[comment]: # ({/b367870a-d1bb976a})

[comment]: # ({c758a482-6c398c8e})

##### mssql.availability.group.get[URI,<user>,<password>] {#mssql-availability-groups}

<br>
Returns availability groups.<br>
Return value: *JSON object*.

Parameters:

-   **URI** - MSSQL server URI (the only supported schema is `sqlserver://`).
Embedded credentials will be ignored.
Since Zabbix 7.0.6, it is possible to specify an instance name as part of the URI, i.e.: `sqlserver://localhost/InstanceName` (no port).
If port is specified, the instance name is ignored;<br>
-   **user, password** - username, password to send to protected MSSQL server.<br>

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/c758a482-6c398c8e})

[comment]: # ({cff7cb15-cd610587})

##### mssql.custom.query[URI,<user>,<password>,queryName,<args...>] {#mssql-custom-query}

<br>
Returns the result of a custom query.<br>
Return value: *JSON object*.

Parameters:

-   **URI** - MSSQL server URI (the only supported schema is `sqlserver://`).
Embedded credentials will be ignored.
Since Zabbix 7.0.6, it is possible to specify an instance name as part of the URI, i.e.: `sqlserver://localhost/InstanceName` (no port).
If port is specified, the instance name is ignored;<br>
-   **user, password** - username, password to send to protected MSSQL server;<br>
-   **queryName** - name of a custom query configured in `Plugins.MSSQL.CustomQueriesDir` without the .sql extension;<br>
-   **args** - one or several comma-separated arguments to pass to a query.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/cff7cb15-cd610587})

[comment]: # ({1ac6c50b-2ccaed02})

##### mssql.db.get {#mssql-db}

<br>
Returns all available MSSQL databases.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/1ac6c50b-2ccaed02})

[comment]: # ({6d8517ce-9a01c58d})

##### mssql.job.status.get {#mssql-job-status}

<br>
Returns the status of jobs.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/6d8517ce-9a01c58d})

[comment]: # ({2a52aabe-82f6b4a7})

##### mssql.last.backup.get {#mssql-last-backup}

<br>
Returns the last backup time for all databases.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/2a52aabe-82f6b4a7})

[comment]: # ({95787e7d-e113d3b4})

##### mssql.local.db.get {#mssql-local-db}

<br>
Returns databases that are participating in an Always On availability group and replica (primary or secondary) and are located on the server that the connection was established to.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/95787e7d-e113d3b4})

[comment]: # ({8f113698-fe193722})

##### mssql.mirroring.get {#mssql-mirroring}

<br>
Returns mirroring info.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/8f113698-fe193722})

[comment]: # ({4bc2a11b-0473c1ed})

##### mssql.nonlocal.db.get {#mssql-nonlocal-db}

<br>
Returns databases that are participating in an Always On availability group and replica (primary or secondary) located on other servers (the database is not local to the SQL Server instance that the connection was established to).<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/4bc2a11b-0473c1ed})

[comment]: # ({36081164-57c1330b})

##### mssql.perfcounter.get {#mssql-perfcounter}

<br>
Returns the performance counters.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/36081164-57c1330b})

[comment]: # ({14087a0e-b73763b6})

##### mssql.ping {#mssql-ping}

<br>
Ping the database.
Test if connection is correctly configured.<br>
Return value: *1* - alive, *0* - not alive.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/14087a0e-b73763b6})

[comment]: # ({068c42ed-6dcbc5f2})

##### mssql.quorum.get {#mssql-quorum}

<br>
Returns the quorum info.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/068c42ed-6dcbc5f2})

[comment]: # ({1dda2a9d-deb94054})

##### mssql.quorum.member.get {#mssql-quorum-member}

<br>
Returns the quorum members.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/1dda2a9d-deb94054})

[comment]: # ({1c63fdb0-33120c2e})

##### mssql.replica.get {#mssql-replica}

<br>
Returns the replicas.<br>
Return value: *JSON object*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/1c63fdb0-33120c2e})

[comment]: # ({6a4b3ea9-c4cbbde9})

##### mssql.version {#mssql-version}

<br>
Returns the MSSQL version.<br>
Return value: *String*.

For more information see the [MSSQL plugin](https://git.zabbix.com/projects/AP/repos/mssql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme.

[comment]: # ({/6a4b3ea9-c4cbbde9})

[comment]: # ({c5fa9eda-mysql})
##### mysql.custom.query[connString,<user>,<password>,queryName,<args...>] {#mysql.custom.query}

<br>
Returns the result of a custom query.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - URI or session name;<br>
-   **user, password** - MySQL login credentials;<br>
-   **queryName** - name of a custom query, must match SQL file name without an extension;<br>
-   **args** - one or several comma-separated arguments to pass to a query.

For more information see the [MySQL plugin](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/mysql/README.md?at=refs%2Fheads%2Frelease%2F7.0) readme, the *Custom queries* section.

[comment]: # ({/c5fa9eda-mysql})

[comment]: # ({a13b93a2-87221485})

##### mysql.db.discovery[connString,<user>,<password>] {#mysql.db.discovery}

<br>
Returns the list of MySQL databases.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: The result of the "show databases" SQL query in LLD JSON format.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials.<br>

[comment]: # ({/a13b93a2-87221485})

[comment]: # ({7e0d7805-661ad031})

##### mysql.db.size[connString,<user>,<password>,<database name>] {#mysql.db.size}

<br>
The database size in bytes.<br>
Return value: Result of the "select coalesce(sum(data_length + index_length),0) as size from information_schema.tables where table_schema=?" SQL query for specific database in bytes.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials;<br>
-   **database name** - the database name.

[comment]: # ({/7e0d7805-661ad031})

[comment]: # ({a3ee5128-c135cdf1})

##### mysql.get_status_variables[connString,<user>,<password>] {#mysql.get.status.variables}

<br>
Values of the global status variables.<br>
Return value: Result of the "show global status" SQL query in JSON format.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials.<br>

[comment]: # ({/a3ee5128-c135cdf1})

[comment]: # ({a67f6196-353c20ea})

##### mysql.ping[connString,<user>,<password>] {#mysql.ping}

<br>
Test if a connection is alive or not.<br>
Return value: *1* - the connection is alive; *0* - the connection is broken (if there is any error presented including AUTH and configuration issues).

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials.<br>

[comment]: # ({/a67f6196-353c20ea})

[comment]: # ({c3d8cc27-baf67c1f})

##### mysql.replication.discovery[connString,<user>,<password>] {#mysql.replication.discovery}

<br>
Returns the list of MySQL replications.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: the result of the `SHOW SLAVE STATUS` or `SHOW REPLICA STATUS` SQL query in LLD JSON format.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials.<br>

[comment]: # ({/c3d8cc27-baf67c1f})

[comment]: # ({0573bd0e-90f6ce4d})

##### mysql.replication.get_slave_status[connString,<user>,<password>,<master host>] {#mysql.replication.get.slave.status}

<br>
The replication status.<br>
Return value: result of the `SHOW SLAVE STATUS` or `SHOW REPLICA STATUS` SQL query in JSON format.

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials;<br>
-   **master host** - the replication master host name.
If none found, an error is returned.
If this parameter is not specified, all hosts are returned.<br>

[comment]: # ({/0573bd0e-90f6ce4d})

[comment]: # ({9a93a3c2-f55a22aa})

##### mysql.version[connString,<user>,<password>] {#mysql.version}

<br>
The MySQL version.<br>
Return value: *String* (with the MySQL instance version).

Parameters:

-   **connString** - the URI or session name;<br>
-   **user, password** - the MySQL login credentials.<br>

[comment]: # ({/9a93a3c2-f55a22aa})

[comment]: # ({976757a5-0afa530f})

##### net.dns.get[<ip>,name,<type>,<timeout>,<count>,<protocol>,"<flags>"] {#net.dns.get}

Performs a DNS query and returns detailed DNS record information.<br>
This item is an extended version of the [`net.dns.record`](/manual/config/items/itemtypes/zabbix_agent#net.dns.record) Zabbix agent item with more record types and customizable flags supported.<br>
Return values: *JSON object*

Parameters:

-   **ip** - the IP address of DNS server (leave empty for the default DNS server);
-   **name** - the DNS name to query;
-   **type** - the record type to be queried (default is *SOA*);
-   **timeout** - the timeout for the request in seconds (default is 1 second);
-   **count** - the number of tries for the request (default is 2);
-   **protocol** - the protocol used to perform DNS queries: *udp* (default) or *tcp*;
-   **flags** - one or more comma-separated arguments to pass to a query.

Comments:

-   The possible values for `type` are: *A*, *NS*, *MD*, *MF*, *CNAME*, *SOA*, *MB*, *MG*, *MR*, *NULL*, *PTR*, *HINFO*, *MINFO*, *MX*, *TXT*, *RP*, *AFSDB*, *X25*, *ISDN*, *RT*, *NSAPPTR*, *SIG*, *KEY*, *PX*, *GPOS*, *AAAA*, *LOC*, *NXT*, *EID*, *NIMLOC*, *SRV*, *ATMA*, *NAPTR*, *KX*, *CERT*, *DNAME*, *OPT*, *APL*, *DS*, *SSHFP*, *IPSECKEY*, *RRSIG*, *NSEC*, *DNSKEY*, *DHCID*, *NSEC3*, *NSEC3PARAM*, *TLSA*, *SMIMEA*, *HIP*, *NINFO*, *RKEY*, *TALINK*, *CDS*, *CDNSKEY*, *OPENPGPKEY*, *CSYNC*, *ZONEMD*, *SVCB*, *HTTPS*, *SPF*, *UINFO*, *UID*, *GID*, *UNSPEC*, *NID*, *L32*, *L64*, *LP*, *EUI48*, *EUI64*, *URI*, *CAA*, *AVC*, *AMTRELAY*.
Note that values must be in uppercase only; lowercase or mixed case values are not supported.
-   For reverse DNS lookups (when `type` is set to *PTR*), you can provide the DNS name in both reversed and non-reversed format (see examples below).
Note that when PTR record is requested, the DNS name is actually an IP address.
-   The possible values for `flags` are: *cdflag* or *nocdflag* (default), *rdflag* (default) or *nordflag*, *dnssec* or *nodnssec* (default), *nsid* or *nonsid* (default), *edns0* (default) or *noedns0*, *aaflag* or *noaaflag* (default), *adflag* or *noadflag* (default).
The `flags` *dnssec* and *nsid* cannot be used together with *noedns0*, as both require *edns0*.
Note that values must be in lowercase only; uppercase case or mixed case values are not supported.
-   Internationalized domain names are not supported, please use IDNA encoded names instead.
-   The output is an object containing DNS record information based on the parameters provided (see [more details](/manual/appendix/items/return_values_net_dns_get)).

Examples:

```bash
net.dns.get[192.0.2.0,example.com,DNSKEY,3,3,tcp,"cdflag,rdflag,nsid"]

net.dns.get[,198.51.100.1,PTR,,,,"cdflag,rdflag,nsid"]
net.dns.get[,1.100.51.198.in-addr.arpa,PTR,,,,"cdflag,rdflag,nsid"]

net.dns.get[,2a00:1450:400f:800::200e,PTR,,,,"cdflag,rdflag,nsid"]
net.dns.get[,e.0.0.2.0.0.0.0.0.0.0.0.0.0.0.0.0.0.8.0.f.0.0.4.0.5.4.1.0.0.a.2.ip6.arpa,PTR,,,,"cdflag,rdflag,nsid"]
```

[comment]: # ({/976757a5-0afa530f})

[comment]: # ({6cf4c80f-9773f5ca})

##### oracle.diskgroups.stats[connString,<user>,<password>,<service>,<diskgroup>] {#oracle.diskgroups.stats}

<br>
Returns the Automatic Storage Management (ASM) disk groups statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **diskgroup** - the name of the ASM disk group to query.

[comment]: # ({/6cf4c80f-9773f5ca})

[comment]: # ({e9802758-ecd5f683})

##### oracle.diskgroups.discovery[connString,<user>,<password>,<service>] {#oracle.diskgroups.discovery}

<br>
Returns the list of ASM disk groups.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/e9802758-ecd5f683})

[comment]: # ({45b0e15f-dcf5ffe2})

##### oracle.archive.info[connString,<user>,<password>,<service>,<destination>] {#oracle.archive.info}

<br>
The archive logs statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **destination** - the name of the destination to query.

[comment]: # ({/45b0e15f-dcf5ffe2})

[comment]: # ({d30e5d4d-a1afc726})

##### oracle.cdb.info[connString,<user>,<password>,<service>,<database>] {#oracle.cdb.info}

<br>
The Container Databases (CDBs) information.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **database** - the name of the database to query.

[comment]: # ({/d30e5d4d-a1afc726})

[comment]: # ({94c6c9e5-83723c39})

##### oracle.custom.query[connString,<user>,<password>,<service>,queryName,<args...>] {#oracle.custom.query}

<br>
The result of a custom query.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **queryName** - the name of a custom query, must match SQL file name without an extension;<br>
-   **args** - one or several comma-separated arguments to pass to the query.

Comments:
-   Returned data is automatically converted into JSON.
-   Avoid returning JSON directly from queries, as it will become corrupted when the plugin attempts to convert it into JSON again.

[comment]: # ({/94c6c9e5-83723c39})

[comment]: # ({c64bc1a7-ef413040})

##### oracle.datafiles.stats[connString,<user>,<password>,<service>] {#oracle.datafiles.stats}

<br>
Returns the data files statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.

[comment]: # ({/c64bc1a7-ef413040})

[comment]: # ({3c0135b5-3aee96da})

##### oracle.db.discovery[connString,<user>,<password>,<service>] {#oracle.db.discovery}

<br>
Returns the list of databases.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/3c0135b5-3aee96da})

[comment]: # ({6dcc4642-d1925e26})

##### oracle.fra.stats[connString,<user>,<password>,<service>] {#oracle.fra.stats}

<br>
Returns the Fast Recovery Area (FRA) statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/6dcc4642-d1925e26})

[comment]: # ({b2827daf-d0b09033})

##### oracle.instance.info[connString,<user>,<password>,<service>] {#oracle.instance.info}

<br>
The instance statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/b2827daf-d0b09033})

[comment]: # ({884b5b01-e6cb70e2})

##### oracle.pdb.info[connString,<user>,<password>,<service>,<database>] {#oracle.pdb.info}

<br>
The Pluggable Databases (PDBs) information.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **database** - the name of the database to query.

[comment]: # ({/884b5b01-e6cb70e2})

[comment]: # ({1b8bb580-7cabfeb8})

##### oracle.pdb.discovery[connString,<user>,<password>,<service>] {#oracle.pdb.discovery}

<br>
Returns the list of PDBs.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/1b8bb580-7cabfeb8})

[comment]: # ({6a3e3b5e-2ca3eeaf})

##### oracle.pga.stats[connString,<user>,<password>,<service>] {#oracle.pga.stats}

<br>
Returns the Program Global Area (PGA) statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/6a3e3b5e-2ca3eeaf})

[comment]: # ({3df3b4b9-e13b9288})

##### oracle.ping[connString,<user>,<password>,<service>] {#oracle.ping}

<br>
Test whether a connection to Oracle can be established.<br>
Return value: *1* - the connection is successful; *0* - the connection is broken (if there is any error presented including AUTH and configuration issues).

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

Examples:

```default
oracle.ping[tcp://127.0.0.1:1521,ZABBIX_MON,zabbix,xe]
oracle.ping[localhost,ZABBIX_MON,zabbix,xe]
oracle.ping[zbx_tns_example,ZABBIX_MON,zabbix,xe]
oracle.ping["(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=localhost)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=xe)))",ZABBIX_MON,zabbix]
```

[comment]: # ({/3df3b4b9-e13b9288})

[comment]: # ({b4c359e7-77cd7d3d})

##### oracle.proc.stats[connString,<user>,<password>,<service>] {#oracle.proc.stats}

<br>
Returns the processes statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/b4c359e7-77cd7d3d})

[comment]: # ({575d6a63-f219cf27})

##### oracle.redolog.info[connString,<user>,<password>,<service>] {#oracle.redolog.info}

<br>
The log file information from the control file.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/575d6a63-f219cf27})

[comment]: # ({49bc9bda-2008672b})

##### oracle.sga.stats[connString,<user>,<password>,<service>] {#oracle.sga.stats}

<br>
Returns the System Global Area (SGA) statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/49bc9bda-2008672b})

[comment]: # ({b3e05055-2a343448})

##### oracle.sessions.stats[connString,<user>,<password>,<service>,<lockMaxTime>] {#oracle.sessions.stats}

<br>
Returns the sessions statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **lockMaxTime** - the maximum session lock duration in seconds to count the session as a prolongedly locked.
Default: 600 seconds.

[comment]: # ({/b3e05055-2a343448})

[comment]: # ({d98390dd-585ccbd4})

##### oracle.sys.metrics[connString,<user>,<password>,<service>,<duration>] {#oracle.sys.metrics}

<br>
Returns a set of system metric values.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **duration** - the capturing interval (in seconds) of system metric values.
Possible values: *60* — long duration (default), *15* — short duration.

[comment]: # ({/d98390dd-585ccbd4})

[comment]: # ({76cd1c3c-4ad20624})

##### oracle.sys.params[connString,<user>,<password>,<service>] {#oracle.sys.params}

<br>
Returns a set of system parameter values.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.<br>

[comment]: # ({/76cd1c3c-4ad20624})

[comment]: # ({94ccb44e-fd9b5b8e})

##### oracle.ts.stats[connString,<user>,<password>,<service>,<tablespace>,<type>,<conname>] {#oracle.ts.stats}

<br>
Returns the tablespaces statistics.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **tablespace** - name of the tablespace to query.
Default (if left empty and `type` is set):
    - "TEMP" (if `type` is set to "TEMPORARY");
    - "USERS" (if `type` is set to "PERMANENT").
-   **type** - the type of the tablespace to query.
Default (if `tablespace` is set): "PERMANENT".
-   **conname** - name of the container for which the information is required.

If `tablespace`, `type`, or `conname` is omitted, the item will return tablespace statistics for all matching containers (including PDBs and CDB).

[comment]: # ({/94ccb44e-fd9b5b8e})

[comment]: # ({0a1e94c5-836285d4})

##### oracle.ts.discovery[connString,<user>,<password>,<service>] {#oracle.ts.discovery}

<br>
Returns a list of tablespaces.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.

[comment]: # ({/0a1e94c5-836285d4})

[comment]: # ({5e24c448-213a30fa})

##### oracle.user.info[connString,<user>,<password>,<service>,<username>] {#oracle.user.info}

<br>
Returns Oracle user information.<br>
Return value: *JSON object*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name;<br>
-   **username** - the username for which the information is needed.
Lowercase usernames are not supported.
Default: current user.

[comment]: # ({/5e24c448-213a30fa})

[comment]: # ({4dd048a2-6727a9fe})
##### oracle.version[connString,<user>,<password>,<service>] {#oracle.version}

<br>
Returns the database server version.<br>
Return value: *String*.

Parameters:

-   **connString** - it can be:<br>
    -   the URI - if no session with the given name is found, and `Plugins.Oracle.ResolveTNS` is set to false.
    If it contains a schema (e.g., "tcp://"), port (e.g., 1521) or both, the ResolveTNS option will not be taken into account, and it anyway will be treated as URI;<br>
    -   session name - if such a name is found in the plugin configuration file;<br>
    -   TNS key (supported since Zabbix 7.0.19) - if the ResolveTNS option is set to true, and none of the above conditions apply;<br>
    -   TNS value (supported since Zabbix 7.0.19) - if it starts with the open bracket “(“ (leading spaces ignored).
    In this case, the ResolveTNS option is not taken into account.<br>
-   **user** - the Oracle username, supports appending one of the login options `as sysdba`, `as sysoper`, `as sysasm`, `as sysbackup`, `as sysdg`, `as syskm`, or `as sysrac` in the format `user as sysdba` (a login option is case-insensitive, must not contain a trailing space).
Note that only `as sysdba`, `as sysoper`, or `as sysasm` login options are supported before Zabbix 7.0.18;<br>
-   **password** - the Oracle password;<br>
-   **service** - the Oracle service name.

[comment]: # ({/4dd048a2-6727a9fe})

[comment]: # ({22c78674-681f20c2})

##### pgsql.autovacuum.count[uri,<username>,<password>,<database name>] {#pgsql.autovacuum.count}

<br>
The number of autovacuum workers.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/22c78674-681f20c2})

[comment]: # ({f76d0a72-d00cb61c})

##### pgsql.archive[uri,<username>,<password>,<database name>] {#pgsql.archive}

<br>
The information about archived files.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/f76d0a72-d00cb61c})

[comment]: # ({ea93c199-00011d59})

##### pgsql.bgwriter[uri,<username>,<password>,<database name>] {#pgsql.bgwriter}

<br>
The combined number of checkpoints for the database cluster, broken down by checkpoint type.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/ea93c199-00011d59})

[comment]: # ({ae720a2a-00ab276d})

##### pgsql.cache.hit[uri,<username>,<password>,<database name>] {#pgsql.cache.hit}

<br>
The PostgreSQL buffer cache hit rate.<br>
Return value: *Float*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/ae720a2a-00ab276d})

[comment]: # ({03ce9aae-32909ece})

##### pgsql.connections[uri,<username>,<password>,<database name>] {#pgsql.connections}

<br>
Returns connections by type.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/03ce9aae-32909ece})

[comment]: # ({54ecaf29-21431ffe})

##### pgsql.custom.query[uri,<username>,<password>,queryName,<args...>] {#pgsql.custom.query}

<br>
Returns the result of a custom query.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **queryName** - the name of a custom query, must match the SQL file name without an extension;<br>
-   **args** - one or several comma-separated arguments to pass to a query.

[comment]: # ({/54ecaf29-21431ffe})

[comment]: # ({e5193e7e-11f6be08})

##### pgsql.db.age[uri,<username>,<password>,<database name>] {#pgsql.db.age}

<br>
The age of the oldest FrozenXID of the database.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/e5193e7e-11f6be08})

[comment]: # ({6f17b53f-ae9c9740})

##### pgsql.db.bloating_tables[uri,<username>,<password>,<database name>] {#pgsql.db.bloating.tables}

<br>
The number of bloating tables per database.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/6f17b53f-ae9c9740})

[comment]: # ({0576908c-bead66f0})

##### pgsql.db.discovery[uri,<username>,<password>,<database name>] {#pgsql.db.discovery}

<br>
The list of PostgreSQL databases.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/0576908c-bead66f0})

[comment]: # ({6bc482ee-a209d73f})

##### pgsql.db.size[uri,<username>,<password>,<database name>] {#pgsql.db.size}

<br>
The database size in bytes.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/6bc482ee-a209d73f})

[comment]: # ({18f22f41-2a2e3c05})

##### pgsql.dbstat[uri,<username>,<password>,<database name>] {#pgsql.dbstat}

<br>
Collects the statistics per database.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/18f22f41-2a2e3c05})

[comment]: # ({92c404fa-96f0fa06})

##### pgsql.dbstat.sum[uri,<username>,<password>,<database name>] {#pgsql.dbstat.sum}

<br>
The summarized data for all databases in a cluster.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/92c404fa-96f0fa06})

[comment]: # ({4f4ff5b5-14ca0aec})

##### pgsql.locks[uri,<username>,<password>,<database name>] {#pgsql.locks}

<br>
The information about granted locks per database.
Used for [low-level discovery](/manual/discovery/low_level_discovery).<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/4f4ff5b5-14ca0aec})

[comment]: # ({2f79f035-f37282e1})

##### pgsql.oldest.xid[uri,<username>,<password>,<database name>] {#pgsql.oldest.xid}

<br>
The age of the oldest XID.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/2f79f035-f37282e1})

[comment]: # ({76bd675e-a61feaf8})

##### pgsql.ping[uri,<username>,<password>,<database name>] {#pgsql.ping}

<br>
Tests whether a connection is alive or not.<br>
Return value: *1* - the connection is alive; *0* - the connection is broken (if there is any error presented including AUTH and configuration issues).

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/76bd675e-a61feaf8})

[comment]: # ({a11a211b-1240f49d})

##### pgsql.queries[uri,<username>,<password>,<database name>,time period] {#pgsql.queries}

<br>
Queries metrics by execution time.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used);<br>
-   **time period** - the execution time limit for the count of slow queries (must be a positive integer).

[comment]: # ({/a11a211b-1240f49d})

[comment]: # ({47358084-7da2d7a1})

##### pgsql.replication.count[uri,<username>,<password>] {#pgsql.replication.count}

<br>
The number of standby servers.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/47358084-7da2d7a1})

[comment]: # ({10745ed9-46c214a7})

##### pgsql.replication.process[uri,<username>,<password>] {#pgsql.replication.process}

<br>
The flush lag, write lag and replay lag per each sender process.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/10745ed9-46c214a7})

[comment]: # ({0218eeb9-4e97798b})

##### pgsql.replication.process.discovery[uri,<username>,<password>] {#pgsql.replication.process.discovery}

<br>
The replication process name discovery.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/0218eeb9-4e97798b})

[comment]: # ({03869f1d-2db43ebf})

##### pgsql.replication.recovery_role[uri,<username>,<password>] {#pgsql.replication.recovery.role}

<br>
The recovery status.<br>
Return value: *0* - master mode; *1* - recovery is still in progress (standby mode).

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/03869f1d-2db43ebf})

[comment]: # ({fa4ca4ae-0b42de61})

##### pgsql.replication.status[uri,<username>,<password>] {#pgsql.replication.status}

<br>
The status of replication.<br>
Return value: *0* - streaming is down; *1* - streaming is up; *2* - master mode.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/fa4ca4ae-0b42de61})

[comment]: # ({733430cc-dce31b13})

##### pgsql.replication_lag.b[uri,<username>,<password>] {#pgsql.replication.lag.b}

<br>
The replication lag in bytes.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/733430cc-dce31b13})

[comment]: # ({39a7c467-911ce6f3})

##### pgsql.replication_lag.sec[uri,<username>,<password>] {#pgsql.replication.lag.sec}

<br>
The replication lag in seconds.<br>
Return value: *Integer*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials.

[comment]: # ({/39a7c467-911ce6f3})

[comment]: # ({f073e1ef-a81f90e6})

##### pgsql.uptime[uri,<username>,<password>,<database name>] {#pgsql.uptime}

<br>
The PostgreSQL uptime in milliseconds.<br>
Return value: *Float*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/f073e1ef-a81f90e6})

[comment]: # ({b01a8d76-35ce2a14})
##### pgsql.version[uri,<username>,<password>,<database name>] {#pgsql.version}

<br>
Returns PostgreSQL version.<br>
Return value: *String*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/b01a8d76-35ce2a14})

[comment]: # ({865f7648-3a4ac3ad})

##### pgsql.wal.stat[uri,<username>,<password>,<database name>] {#pgsql.wal.stat}

<br>
The WAL statistics.<br>
Return value: *JSON object*.

Parameters:

-   **uri** - the URI or session name;<br>
-   **username, password** - the PostgreSQL credentials;<br>
-   **database name** - the database name (if omitted, the value of [Plugins.PostgreSQL.Default.Database](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin#parameters) from postgresql.conf is used).<br>

[comment]: # ({/865f7648-3a4ac3ad})

[comment]: # ({0b05f7ca-fb03aca5})

##### redis.config[connString,<password>,<pattern>] {#redis.config}

<br>
Gets the configuration parameters of a Redis instance that match the pattern.<br>
Return value: *JSON* - if a glob-style pattern was used; single value - if a pattern did not contain any wildcard character.

Parameters:

-   **connString** - the URI or session name;<br>
-   **password** - the Redis password;<br>
-   **pattern** - a glob-style pattern (*\** by default).

Comment:

-   Security warning: `redis.config` runs the Redis `CONFIG GET` command and may return sensitive configuration parameters (for example `requirepass`, `masterauth`, TLS-related settings, and other secrets).
Using the default pattern (`*`) or wide patterns may expose these secrets to anyone with permission to view item values in Zabbix.

[comment]: # ({/0b05f7ca-fb03aca5})

[comment]: # ({2332f252-8c5408f6})

##### redis.info[connString,<password>,<section>] {#redis.info}

<br>
Gets the output of the INFO command.<br>
Return value: *JSON* - the output is serialized as JSON.

Parameters:

-   **connString** - the URI or session name;<br>
-   **password** - the Redis password;<br>
-   **section** - the [section](https://redis.io/commands/info) of information (*default* by default).<br>

[comment]: # ({/2332f252-8c5408f6})

[comment]: # ({8a82f58e-7952fb43})

##### redis.ping[connString,<password>] {#redis.ping}

<br>
Test if a connection is alive or not.<br>
Return value: *1* - the connection is alive; *0* - the connection is broken (if there is any error presented including AUTH and configuration issues).

Parameters:

-   **connString** - the URI or session name;<br>
-   **password** - the Redis password.<br>

[comment]: # ({/8a82f58e-7952fb43})

[comment]: # ({68b1ad5c-e6d86f50})

##### redis.slowlog.count[connString,<password>] {#redis.slowlog.count}

<br>
The number of slow log entries since Redis was started.<br>
Return value: *Integer*.

Parameters:

-   **connString** - the URI or session name;<br>
-   **password** - the Redis password.<br>

[comment]: # ({/68b1ad5c-e6d86f50})

[comment]: # ({4b7fbb87-74faa2be})

##### smart.attribute.discovery {#smart.attribute.discovery}

<br>
Returns a list of S.M.A.R.T. device attributes.<br>
Return value: *JSON object*.

Comments:

-   The following macros and their values are returned: {\#NAME}, {\#DISKTYPE}, {\#ID}, {\#ATTRNAME}, {\#THRESH};
-   HDD, SSD and NVME drive types are supported.
Drives can be alone or combined in a RAID.
{\#NAME} will have an add-on in case of RAID, e.g: {"{\#NAME}": "/dev/sda cciss,2"}.

[comment]: # ({/4b7fbb87-74faa2be})

[comment]: # ({5c20bb46-c0ca5d9d})

##### smart.disk.discovery[<type>] {#smart.disk.discovery}

<br>
Returns a list of S.M.A.R.T. devices.<br>
Return value: *JSON object*.

Parameter:

-   **type** - specifies a value to scan for the disks.
Possible values: *id*, *name* (default).
*id* is not supported on Windows, and will return an error if selected

Comments:

-   The following macros and their values are returned: {\#NAME}, {\#DISKTYPE}, {\#MODEL}, {\#SN}, {\#PATH}, {\#ATTRIBUTES}, {\#RAIDTYPE};
-   HDD, SSD and NVME drive types are supported.
If a drive does not belong to a RAID, the {\#RAIDTYPE} will be empty.
{\#NAME} will have an add-on in case of RAID, e.g: {"{\#NAME}": "/dev/sda cciss,2"}.

[comment]: # ({/5c20bb46-c0ca5d9d})

[comment]: # ({8efc1201-85fda450})

##### smart.disk.get[<path>,<raid type>] {#smart.disk.get}

<br>
Returns all available properties of S.M.A.R.T. devices.<br>
Return value: *JSON object*.

Parameters:

-   **path** - the disk path, the {\#PATH} macro may be used as a value;<br>
-   **raid_type** - the RAID type, the {\#RAID} macro may be used as a value

Comments:

-   HDD, SSD and NVME drive types are supported.
Drives can be alone or combined in a RAID;<br>
-   The data includes smartctl version and call arguments, and additional fields:<br>*disk\_name* - holds the name with the required add-ons for RAID discovery, e.g: {"disk\_name": "/dev/sda cciss,2"}<br>*disk\_type* - holds the disk type HDD, SSD, or NVME, e.g: {"disk\_type": "ssd"};<br>
-   If no parameters are specified, the item will return information about all disks.

[comment]: # ({/8efc1201-85fda450})

[comment]: # ({57eccce8-a2e1203a})

##### systemd.unit.get[unit name,<interface>] {#systemd.unit.get}

<br>
Returns all properties of a systemd unit.<br>
Return value: *JSON object*.

Parameters:

-   **unit name** - the unit name (you may want to use the {\#UNIT.NAME} macro in item prototype to discover the name);<br>
-   **interface** - the unit interface type, possible values: *Unit* (default), *Service*, *Socket*, *Device*, *Mount*, *Automount*, *Swap*, *Target*, *Path*.

Comments:

-   This item is supported on Linux platform only;
-   LoadState, ActiveState and UnitFileState for Unit interface are returned as text and integer: `"ActiveState":{"state":1,"text":"active"}`.

[comment]: # ({/57eccce8-a2e1203a})

[comment]: # ({4e7e754c-04d19e13})

##### systemd.unit.info[unit name,<property>,<interface>] {#systemd.unit.info}

<br>
A systemd unit information.<br>
Return value: *String*.

Parameters:

-   **unit name** - the unit name (you may want to use the {\#UNIT.NAME} macro in item prototype to discover the name);<br>
-   **property** - unit property (e.g. ActiveState (default), LoadState, Description);
-   **interface** - the unit interface type (e.g. Unit (default), Socket, Service).

Comments:

-   This item is supported on Linux platform only;
-   This item allows to retrieve a specific property from specific type of interface as described in [dbus API](https://www.freedesktop.org/wiki/Software/systemd/dbus/).

Examples:

```default
systemd.unit.info["{#UNIT.NAME}"] #collect active state (active, reloading, inactive, failed, activating, deactivating) info on discovered systemd units
systemd.unit.info["{#UNIT.NAME}",LoadState] #collect load state info on discovered systemd units
systemd.unit.info[mysqld.service,Id] #retrieve the service technical name (mysqld.service)
systemd.unit.info[mysqld.service,Description] #retrieve the service description (MySQL Server)
systemd.unit.info[mysqld.service,ActiveEnterTimestamp] #retrieve the last time the service entered the active state (1562565036283903)
systemd.unit.info[dbus.socket,NConnections,Socket] #collect the number of connections from this socket unit
```

[comment]: # ({/4e7e754c-04d19e13})

[comment]: # ({7b51879a-28908462})

##### systemd.unit.discovery[<type>] {#systemd.unit.discovery}

<br>
List of systemd units and their details.
Used for [low-level discovery](/manual/discovery/low_level_discovery/examples/systemd).<br>
Return value: *JSON object*.

Parameter:

-   **type** - possible values: *all*, *automount*, *device*, *mount*, *path*, *service* (default), *socket*, *swap*, *target*.

This item is supported on Linux platform only.

[comment]: # ({/7b51879a-28908462})

[comment]: # ({b89cdd94-9a731445})

##### web.certificate.get[hostname,<port>,<address>] {#web.certificate.get}

<br>
Validates the certificates and returns certificate details.<br>
Return value: *JSON object*.

Parameters:

-   **hostname** - can be either IP or DNS.<br>May contain the URL scheme (*https* only), path (it will be ignored), and port.<br>If a port is provided in both the first and the second parameters, their values must match.<br>If address (the 3rd parameter) is specified, the hostname is only used for SNI and hostname verification;<br>
-   **port** - the port number (default is 443 for HTTPS);<br>
-   **address** - can be either IP or DNS.
If specified, it will be used for connection, and hostname (the 1st parameter) will be used for SNI, and host verification.
In case, the 1st parameter is an IP and the 3rd parameter is DNS, the 1st parameter will be used for connection, and the 3rd parameter will be used for SNI and host verification.

Comments:

-   This item turns unsupported if the destination specified in the host configuration does not exist, is unavailable, or if the TLS handshake fails with any error except an invalid certificate;<br>
-   Currently, AIA (Authority Information Access) X.509 extension, CRLs and OCSP (including OCSP stapling), and Certificate Transparency are not supported;
-   JSON response fields:
    -   *x509*: contains the details of the X.509 certificate.
        -   *version*: the X.509 version (e.g., ``3``).
        -   *serial_number*: the serial number of the certificate.
        -   *signature_algorithm*: the algorithm used to sign the certificate (e.g., ``SHA256-RSA``).
        -   *issuer*: the issuer of the certificate.
        -   *not_before*: the start date of the certificate's validity.
        -   *not_after*: the expiration date of the certificate.
        -   *subject*: the subject of the certificate.
        -   *public_key_algorithm*: the algorithm used for the public key (e.g., ``RSA``).
        -   *alternative_names*: subject alternative names (if present), otherwise ``null``.
    -   result: contains the validation result.
        -   *value*: the validation status (see possible values below).
        -   *message*: detailed validation message (e.g., ``"certificate verified successfully"``).
    -   *sha1_fingerprint*: the SHA-1 fingerprint of the certificate.
    -   *sha256_fingerprint*: the SHA-256 fingerprint of the certificate.
-   The ``$.result.value`` field indicates the certificate validation result.
Possible values include:
    -   *valid* – the certificate is valid and trusted.
    -   *valid-but-self-signed* – the certificate is valid but self-signed, meaning its subject matches its issuer.
    -   *invalid* – the certificate is invalid due to an issue such as expiration, incorrect hostname, or an unknown signing authority.

Example:

```bash
web.certificate.get[example.com,443]
```

JSON Response:

```json
{
  "x509": {
    "version": 3,
    "serial_number": "0ad893bafa68b0b7fb7a404f06ecaf9a",
    "signature_algorithm": "ECDSA-SHA384",
    "issuer": "CN=DigiCert Global G3 TLS ECC SHA384 2020 CA1,O=DigiCert Inc,C=US",
    "not_before": {
      "value": "Jan 15 00:00:00 2025 GMT",
      "timestamp": 1736899200
    },
    "not_after": {
      "value": "Jan 15 23:59:59 2026 GMT",
      "timestamp": 1768521599
    },
    "subject": "CN=*.example.com,O=Internet Corporation for Assigned Names and Numbers,L=Los Angeles,ST=California,C=US",
    "public_key_algorithm": "ECDSA",
    "alternative_names": [
      "*.example.com",
      "example.com"
    ]
  },
  "result": {
    "value": "valid",
    "message": "certificate verified successfully"
  },
  "sha1_fingerprint": "310db7af4b2bc9040c8344701aca08d0c69381e3",
  "sha256_fingerprint": "455943cf819425761d1f950263ebf54755d8d684c25535943976f488bc79d23b"
}
```

[comment]: # ({/b89cdd94-9a731445})
