[comment]: # ({cf294fa5-3338d031})
# 15 Upgrade notes for 7.0.4

[comment]: # ({/cf294fa5-3338d031})

[comment]: # ({b7a15027-ccef04e3})

## Breaking changes

[comment]: # ({/b7a15027-ccef04e3})

[comment]: # ({5e8d1de2-2ac1b413})
#### Changes in the resolution of certain built-in macros

The behavior of resolving the macros `{HOST.CONN}`, `{HOST.DNS}`, `{HOST.IP}`, `{EVENT.CAUSE.*}`, `{EVENT.TAGS.*}`, and `{EVENT.SYMPTOMS}` has been corrected for consistency with other built-in macros. Now, they will resolve to `*UNKNOWN*` if an error occurs while evaluating their value.

As a result of this change, to ensure proper functionality, it is necessary to update the media types for the following integrations: [iTop](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/itop?at=refs%2Fheads%2Frelease%2F7.0), [Jira Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [ManageEngine ServiceDesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/manageengine_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [SolarWinds Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/solarwinds?at=refs%2Fheads%2Frelease%2F7.0).

This change may also affect any custom scripts or integrations using the abovementioned macros.

[comment]: # ({/5e8d1de2-2ac1b413})

[comment]: # ({e69b2de0-91abde36})
#### Database restore error with PostgreSQL/TimescaleDB after upgrade from 7.0.0-7.0.4

Using [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) to restore a PostgreSQL or TimescaleDB backup created in Zabbix 7.0.0-7.0.4 will result in a missing `base36_decode` function error, causing the restore to fail.
This error occurs when restoring a backup created with [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

See [known issues](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) for details on fixing this issue manually **before** creating the backup.

If you have not upgraded to Zabbix 7.0.0 yet, note that there should be no such issues for upgrades from pre-7.0 Zabbix versions to 7.0.5.
For upgrade instructions, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-91abde36})

[comment]: # ({f5514ff0-bd220e47})

## Requirements

[comment]: # ({/f5514ff0-bd220e47})

[comment]: # ({88f64c99-30b36451})

#### libevent 2.0.10 required

The minimum required version of libevent has been raised to 2.0.10.

[comment]: # ({/88f64c99-30b36451})

[comment]: # ({58cdb1db-b072cfd3})

## Databases

[comment]: # ({/58cdb1db-b072cfd3})

[comment]: # ({9454a08e-d25e06c0})

#### Database changes

A slow template cloning issue has been resolved by adding indexes for the uuid field. This change may cause long upgrade times on large datasets.

[comment]: # ({/9454a08e-d25e06c0})

[comment]: # ({28af011a-4bb7022f})
#### New index on auditlog table

A new index has been added to the `auditlog` table to improve database and frontend response times when filtering records by *IP* in the [Audit log](/manual/web_interface/frontend_sections/reports/audit).

Note that users with large audit logs may experience extended upgrade times due to the database size.

[comment]: # ({/28af011a-4bb7022f})

[comment]: # ({b689cc51-dc708914})

## Processes

[comment]: # ({/b689cc51-dc708914})

[comment]: # ({7c4e8c0e-f3597d45})

#### Problems no longer cached without enabled services

The service manager no longer caches problems if there are no services enabled. 

The service manager will check for enabled services in configuration cache during startup and cache problems only if there are enabled services; it will also detect when the first service is added/last service removed and will initialize/free the problem cache.

[comment]: # ({/7c4e8c0e-f3597d45})
