[comment]: # ({bedd8e7e-22873601})
# 12 Upgrade notes for 7.0.1

[comment]: # ({/bedd8e7e-22873601})

[comment]: # ({b7a15027-e6bd2985})

## Breaking changes

[comment]: # ({/b7a15027-e6bd2985})

[comment]: # ({ece415d6-9012edf5})
#### Server crash with TimescaleDB after upgrade from 7.0

Upgrading to Zabbix 7.0.1 (or later) from Zabbix 7.0.0 with TimescaleDB results in a server crash.
This issue is caused by a workaround to a compression job issue in the auditlog table in Zabbix 7.0 that irreversibly changed the compression policy of the auditlog table.

See [known issues](/manual/installation/known_issues#server-crash-with-timescaledb-after-upgrade-from-7.0) for details of fixing the auditlog table manually.

Note that there should be no such issues for upgrades from pre-7.0 Zabbix versions to 7.0.1 (or later).
For upgrade instructions, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/ece415d6-9012edf5})

[comment]: # ({e69b2de0-47dea655})
#### Database restore error with PostgreSQL/TimescaleDB after upgrade from 7.0.0-7.0.4

Using [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) to restore a PostgreSQL or TimescaleDB backup created in Zabbix 7.0.0-7.0.4 will result in a missing `base36_decode` function error, causing the restore to fail.
This error occurs when restoring a backup created with [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

See [known issues](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) for details on fixing this issue manually **before** creating the backup.

If you have not upgraded to Zabbix 7.0.0 yet, note that there should be no such issues for upgrades from pre-7.0 Zabbix versions to 7.0.5.
For upgrade instructions, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-47dea655})

[comment]: # ({d336b73c-08d65c3c})

## Other

[comment]: # ({/d336b73c-08d65c3c})

[comment]: # ({5cbba840-d1d6b5e3})
#### New index on auditlog table

A new index has been added to the `auditlog` table to improve database and frontend response times when filtering records by *Recordset ID* in the [Audit log](/manual/web_interface/frontend_sections/reports/audit_log).

Note that users with large audit logs may experience extended upgrade times due to the database size.

[comment]: # ({/5cbba840-d1d6b5e3})

[comment]: # ({b81b1264-8814f21f})
#### Minimum required TimescaleDB version

The minimum required version of TimescaleDB is now 2.13.0.

[comment]: # ({/b81b1264-8814f21f})

[comment]: # ({00b2946f-162dc06f})

#### Server to stop with read-only database

A standalone Zabbix server will now stop if the database becomes read-only.

[comment]: # ({/00b2946f-162dc06f})

[comment]: # ({df7a2c84-14671bdb})
## Items

[comment]: # ({/df7a2c84-14671bdb})

[comment]: # ({b3b524a7-2913900f})
#### VMware event log monitoring

The [vmware.eventlog](/manual/vm_monitoring/vmware_keys#vmware.eventlog) item now also returns user information.

[comment]: # ({/b3b524a7-2913900f})

[comment]: # ({2723d030-47a151ed})
#### DNS service performance

The [net.dns.perf](/manual/config/items/itemtypes/zabbix_agent/#net.dns.perf) item now returns a response time instead of `0` when the DNS server responds with an error code (for example, `NXDOMAIN` or `SERVFAIL`).

[comment]: # ({/2723d030-47a151ed})
