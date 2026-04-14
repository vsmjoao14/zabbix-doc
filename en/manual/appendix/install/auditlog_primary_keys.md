[comment]: # ({c4cea8a3-5b27abf6})
# 4 Preparing auditlog table for partitioning

[comment]: # ({/c4cea8a3-5b27abf6})

[comment]: # ({f697fbbd-9f4e8194})
#### Overview

Some databases (for example, MySQL) require the partitioning column to be part of the table's unique constraint.
Therefore, to partition the `auditlog` table by time, the primary key must be changed from `auditid` to a composite key `auditid` + `clock`.

This section provides instructions for altering the primary key of the `auditlog` table.

[comment]: # ({/f697fbbd-9f4e8194})

[comment]: # ({496f4662-399f6b3f})

::: noteimportant
The instructions provided on this page are designed for advanced users.
Note that these instructions might need to be adjusted for your specific configuration.
Altering the primary key can also be incompatible with future upgrade patches, so manually handling future upgrades may be necessary.
<br><br>
Altering the primary key can be a resource-intensive operation that takes a lot of time depending on the `auditlog` table size.
Stopping Zabbix server and switching Zabbix frontend to [maintenance mode](/manual/web_interface/maintenance_mode) for the time of the alteration is recommended.
However, if absolutely necessary, there is a way to alter the primary key without downtime (see below).
:::

[comment]: # ({/496f4662-399f6b3f})

[comment]: # ({388a49dd-762f2fc8})

Partitioning the `auditlog` table can improve, for example, housekeeping in large setups.
Although Zabbix [housekeeping](/manual/web_interface/frontend_sections/administration/housekeeping) currently cannot take advantage of partitioned tables (except for TimescaleDB), you can disable Zabbix housekeeping and delete partitions using scripts.

Since Zabbix 7.0, the `auditlog` table for TimescaleDB has been converted to a hypertable, which allows the housekeeper to drop data by chunks.
To upgrade the existing `auditlog` table to a hypertable, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/388a49dd-762f2fc8})

[comment]: # ({073b5bd5-271b9416})
#### MySQL

[comment]: # ({/073b5bd5-271b9416})

[comment]: # ({4c0f4fb7-e752da32})
##### Important notes on rebuilding indexes

MySQL automatically rebuilds indexes for the primary key during the `ALTER TABLE` operation.
However, it is highly recommended to also manually rebuild indexes with the `OPTIMIZE TABLE` statement to ensure optimal database performance.

Rebuilding indexes may temporarily require as much additional disk space as the table itself uses.
To obtain the current size of data and indexes, you can execute the following statements:

```sql
ANALYZE TABLE auditlog;
SHOW TABLE STATUS LIKE 'auditlog';
```

If the available disk space is a concern, follow the [Altering primary key without downtime](#altering-primary-key-without-downtime) instructions.
Other options are also available:

-   Increasing the [`sort_buffer_size`](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html) MySQL parameter may help to reduce disk space usage when manually rebuilding indexes.
    However, modifying this variable may impact overall memory usage of the database.
-   Consider freeing up space by deleting potentially unnecessary data.
-   Consider decreasing the *Data storage period* [housekeeper](/manual/web_interface/frontend_sections/administration/housekeeping#overview) parameter before executing the housekeeper.

[comment]: # ({/4c0f4fb7-e752da32})

[comment]: # ({e102e75a-e0cfde87})
##### Altering primary key with downtime

1\. Drop the current `auditlog` table primary key and add the new primary key.

```sql
ALTER TABLE auditlog DROP PRIMARY KEY, ADD PRIMARY KEY (auditid, clock);
```

2\. Rebuild indexes (optional but highly recommended, see [Important notes on rebuilding indexes](#important-notes-on-rebuilding-indexes)).

```sql
OPTIMIZE TABLE auditlog;
```

[comment]: # ({/e102e75a-e0cfde87})

[comment]: # ({0bc984a8-9fb9cdb0})
##### Altering primary key without downtime

Manual method of altering the primary key is described here.
Alternatively, you can use the [pt-online-schema-change](https://docs.percona.com/percona-toolkit/pt-online-schema-change.html) toolkit from Percona.
This toolkit performs the following actions automatically, while also minimizing the space used for altering the `auditlog` table.

1\. Create a new table with the new primary key and create indexes.

```sql
CREATE TABLE `auditlog_new` (
  `auditid`            varchar(25)                               NOT NULL,
  `userid`             bigint unsigned                           NULL,
  `username`           varchar(100)    DEFAULT ''                NOT NULL,
  `clock`              integer         DEFAULT '0'               NOT NULL,
  `ip`                 varchar(39)     DEFAULT ''                NOT NULL,
  `action`             integer         DEFAULT '0'               NOT NULL,
  `resourcetype`       integer         DEFAULT '0'               NOT NULL,
  `resourceid`         bigint unsigned                           NULL,
  `resource_cuid`      varchar(25)                               NULL,
  `resourcename`       varchar(255)    DEFAULT ''                NOT NULL,
  `recordsetid`        varchar(25)                               NOT NULL,
  `details`            longtext                                  NOT NULL,
  PRIMARY KEY (auditid,clock)
) ENGINE=InnoDB;
CREATE INDEX `auditlog_1` ON `auditlog_new` (`userid`,`clock`);
CREATE INDEX `auditlog_2` ON `auditlog_new` (`clock`);
CREATE INDEX `auditlog_3` ON `auditlog_new` (`resourcetype`,`resourceid`);
```

2\. Swap tables.

```sql
RENAME TABLE auditlog TO auditlog_old, auditlog_new TO auditlog;
```

3\. Copy data from the old table to the new table.

```sql
INSERT INTO auditlog SELECT * FROM auditlog_old;
```

This can be done in chunks (multiple `INSERT INTO` statements with `WHERE clock` clauses as needed) to avoid excessive resource usage.

4\. Drop the old table.

```sql
DROP TABLE auditlog_old;
```

[comment]: # ({/0bc984a8-9fb9cdb0})

[comment]: # ({dc8ac96e-381b1eee})
#### PostgreSQL

[comment]: # ({/dc8ac96e-381b1eee})

[comment]: # ({397137db-30f863e9})
##### Important notes on rebuilding indexes

PostgreSQL automatically rebuilds indexes for the primary key during the `ALTER TABLE` operation.
However, it is highly recommended to also manually rebuild indexes with the `REINDEX TABLE CONCURRENTLY` statement to ensure optimal database performance.

Rebuilding indexes may temporarily require up to three times of disk space currently used by indexes.
To obtain the current size of indexes, you can execute the following query:

```sql
SELECT pg_size_pretty(pg_indexes_size('auditlog'));
```

If the available disk space is a concern, follow the [Altering primary key without downtime](#altering-primary-key-without-downtime-1) instructions.
Other options are also available:

-   Increasing the [`maintenance_work_mem`](https://www.postgresql.org/docs/current/runtime-config-resource.html#GUC-MAINTENANCE-WORK-MEM) PostgreSQL parameter may help to reduce disk space usage when manually rebuilding indexes.
    However, modifying this variable may impact overall memory usage of the database.
-   If you have another disk or tablespace with more available space, you might consider changing the temporary storage location for the index rebuild.
    You can set the [`temp_tablespaces`](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-TEMP-TABLESPACES) PostgreSQL parameter to specify a different tablespace for temporary objects.
-   Consider freeing up space by deleting potentially unnecessary data.
-   Consider decreasing the *Data storage period* [housekeeper](/manual/web_interface/frontend_sections/administration/housekeeping#overview) parameter before executing the housekeeper.

[comment]: # ({/397137db-30f863e9})

[comment]: # ({b08f85b7-915b5f5f})
##### Altering primary key with downtime

1\. Drop the current `auditlog` table primary key and add the new primary key.

```sql
ALTER TABLE auditlog DROP CONSTRAINT auditlog_pkey;
ALTER TABLE auditlog ADD PRIMARY KEY (auditid,clock);
```

2\. Rebuild indexes (optional but highly recommended, see [Important notes on rebuilding indexes](#important-notes-on-rebuilding-indexes-1)).

```sql
REINDEX TABLE CONCURRENTLY auditlog;
```

[comment]: # ({/b08f85b7-915b5f5f})

[comment]: # ({adcb7248-998c6861})
##### Altering primary key without downtime

Manual method of altering the primary key is described here.
Alternatively, the `pg_repack` extension can be considered for creating a new table, copying data, and swapping tables.

1\. Create a new table with the new primary key and create indexes.

```sql
CREATE TABLE auditlog_new (
  auditid              varchar(25)                               NOT NULL,
  userid               bigint                                    NULL,
  username             varchar(100)    DEFAULT ''                NOT NULL,
  clock                integer         DEFAULT '0'               NOT NULL,
  ip                   varchar(39)     DEFAULT ''                NOT NULL,
  action               integer         DEFAULT '0'               NOT NULL,
  resourcetype         integer         DEFAULT '0'               NOT NULL,
  resourceid           bigint                                    NULL,
  resource_cuid        varchar(25)                               NULL,
  resourcename         varchar(255)    DEFAULT ''                NOT NULL,
  recordsetid          varchar(25)                               NOT NULL,
  details              text            DEFAULT ''                NOT NULL,
  PRIMARY KEY (auditid,clock)
);
CREATE INDEX auditlog_new_1 ON auditlog_new (userid,clock);
CREATE INDEX auditlog_new_2 ON auditlog_new (clock);
CREATE INDEX auditlog_new_3 ON auditlog_new (resourcetype,resourceid);
```

2\. Swap tables.

```sql
ALTER TABLE auditlog RENAME TO auditlog_old;
ALTER TABLE auditlog_new RENAME TO auditlog;
```

3\. Copy data from the old table to the new table.

```sql
INSERT INTO auditlog SELECT * FROM auditlog_old;
```

This can be done in chunks (multiple `INSERT INTO` statements with `WHERE clock` clauses as needed) to avoid excessive resource usage.

4\. Drop the old table.

```sql
DROP TABLE auditlog_old;
```

[comment]: # ({/adcb7248-998c6861})

[comment]: # ({2a8e17b6-2132d968})
#### Oracle

[comment]: # ({/2a8e17b6-2132d968})

[comment]: # ({6342e7f9-f5959ede})
##### Important notes on rebuilding indexes

Oracle automatically rebuilds indexes for the primary key during the `ALTER TABLE` operation.
However, it is highly recommended to also manually rebuild indexes with the `ALTER INDEX <index> REBUILD PARALLEL` statements to ensure optimal database performance.

Rebuilding indexes may temporarily require significant disk space.

If the available disk space is a concern, follow the [Altering primary key without downtime](#altering-primary-key-without-downtime-2) instructions.
Other options are also available:

-   Increasing the [`SORT_AREA_SIZE`](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/SORT_AREA_SIZE.html) Oracle parameter may help to reduce disk space usage when manually rebuilding indexes.
    However, modifying this variable will impact the overall memory usage of the database.
-   You can set parallel degree using the PARALLEL clause, for example: `ALTER INDEX auditlog_1 REBUILD PARALLEL 4`
-   Consider freeing up space by deleting potentially unnecessary data.
-   Consider decreasing the *Data storage period* [housekeeper](/manual/web_interface/frontend_sections/administration/housekeeping#overview) parameter before executing the housekeeper.

[comment]: # ({/6342e7f9-f5959ede})

[comment]: # ({c4f768d3-221f8287})
##### Altering primary key with downtime

1\. Retrieve the constraint name.

```sql
SELECT CONSTRAINT_NAME FROM all_constraints WHERE TABLE_NAME = 'AUDITLOG' AND CONSTRAINT_TYPE = 'P';
```

2\. Drop the current `auditlog` table primary key and add the new primary key.

```sql
ALTER TABLE auditlog DROP CONSTRAINT <constraint_name>;
ALTER TABLE auditlog ADD CONSTRAINT auditlog_pk PRIMARY KEY (auditid, clock);
```

3\. Rebuild indexes (optional but highly recommended, see [Important notes on rebuilding indexes](#important-notes-on-rebuilding-indexes-2)).

3.1\. Get index names.

```sql
SELECT index_name FROM user_indexes WHERE table_name='AUDITLOG';
```

3.2\. Rebuild each index.

```sql
ALTER INDEX auditlog_pk REBUILD PARALLEL;
ALTER INDEX auditlog_1 REBUILD PARALLEL;
ALTER INDEX auditlog_2 REBUILD PARALLEL;
ALTER INDEX auditlog_3 REBUILD PARALLEL;
```

[comment]: # ({/c4f768d3-221f8287})

[comment]: # ({65243f1c-af258bb0})
##### Altering primary key without downtime

1\. Create a new table with the new primary key and create indexes.

```sql
CREATE TABLE auditlog_new (
  auditid              nvarchar2(25)                             ,
  userid               number(20)                                NULL,
  username             nvarchar2(100)  DEFAULT ''                ,
  clock                number(10)      DEFAULT '0'               NOT NULL,
  ip                   nvarchar2(39)   DEFAULT ''                ,
  action               number(10)      DEFAULT '0'               NOT NULL,
  resourcetype         number(10)      DEFAULT '0'               NOT NULL,
  resourceid           number(20)                                NULL,
  resource_cuid        nvarchar2(25)                             ,
  resourcename         nvarchar2(255)  DEFAULT ''                ,
  recordsetid          nvarchar2(25)                             ,
  details              nclob           DEFAULT ''                ,
  PRIMARY KEY (auditid,clock)
);
CREATE INDEX auditlog_new_1 ON auditlog_new (userid,clock);
CREATE INDEX auditlog_new_2 ON auditlog_new (clock);
CREATE INDEX auditlog_new_3 ON auditlog_new (resourcetype,resourceid);
```

2\. Swap tables.

```sql
ALTER TABLE auditlog RENAME TO auditlog_old;
ALTER TABLE auditlog_new RENAME TO auditlog;
```

3\. Copy data from the old table to the new table.

```sql
INSERT INTO auditlog SELECT * FROM auditlog_old;
```

This can be done in chunks (multiple `INSERT INTO` statements with `WHERE clock` clauses as needed) to avoid excessive resource usage.

4\. Drop the old table.

```sql
DROP TABLE auditlog_old;
```

[comment]: # ({/65243f1c-af258bb0})

[comment]: # ({33200567-31083cb3})
#### See also

-   [Database upgrade to primary keys](/manual/appendix/install/db_primary_keys)

[comment]: # ({/33200567-31083cb3})
