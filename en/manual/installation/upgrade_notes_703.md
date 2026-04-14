[comment]: # ({74a22615-254ce993})
# 14 Upgrade notes for 7.0.3

[comment]: # ({/74a22615-254ce993})

[comment]: # ({b7a15027-219807e4})
## Breaking changes

[comment]: # ({/b7a15027-219807e4})

[comment]: # ({e69b2de0-0fa4cf9d})
#### Database restore error with PostgreSQL/TimescaleDB after upgrade from 7.0.0-7.0.4

Using [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) to restore a PostgreSQL or TimescaleDB backup created in Zabbix 7.0.0-7.0.4 will result in a missing `base36_decode` function error, causing the restore to fail.
This error occurs when restoring a backup created with [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

See [known issues](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) for details on fixing this issue manually **before** creating the backup.

If you have not upgraded to Zabbix 7.0.0 yet, note that there should be no such issues for upgrades from pre-7.0 Zabbix versions to 7.0.5.
For upgrade instructions, see [Upgrading TimescaleDB schema](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-0fa4cf9d})

[comment]: # ({d336b73c-5f1f68cb})
## Other

[comment]: # ({/d336b73c-5f1f68cb})

[comment]: # ({c573f2b8-54bd3d18})

#### Database patch removing redundant index

An optional database patch has been added for removing a redundant `userdirectory_usrgrp_3` index during the upgrade.

[comment]: # ({/c573f2b8-54bd3d18})
