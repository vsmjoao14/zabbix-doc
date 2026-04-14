[comment]: # ({31139eac-9c6ef8ce})
# 3 Securing Oracle

[comment]: # ({/31139eac-9c6ef8ce})

[comment]: # ({02a97e07-63c3fcd8})
#### Overview

This section contains best practices for securing an Oracle database.

::: noteclassic
For a basic setup, see the default [Oracle database creation](/manual/appendix/install/oracle) instructions, which include creating the 'zabbix' user with full privileges on the Zabbix database.
This user is the database owner that also has the necessary privileges for modifying the database structure when [upgrading](/manual/installation/upgrade) Zabbix.
:::

To improve security, creating additional database users with minimal privileges is recommended.
These users should be configured based on the [principle of least privilege](/manual/best_practices/security/access_control#principle-of-least-privilege),
that is, they should only have privileges that are essential for performing the intended functions.

::: noteimportant
The support for Oracle DB is deprecated since Zabbix 7.0.
:::

[comment]: # ({/02a97e07-63c3fcd8})

[comment]: # ({2b087e5a-4e42615b})
#### Creating users

Assuming that the pluggable database (PDB) owner is `usr_owner`, creating two additional users with the corresponding privileges (for daily operations) are recommended:

-   **usr_srv** - user for running Zabbix server;
-   **usr_web** - user for running Zabbix frontend and API.

These users must be created by the PDB owner (`usr_owner`) using the following commands:

```sql
CREATE USER usr_srv IDENTIFIED BY "usr_srv" DEFAULT TABLESPACE "usr_owner" TEMPORARY TABLESPACE temp;
CREATE USER usr_web IDENTIFIED BY "usr_web" DEFAULT TABLESPACE "usr_owner" TEMPORARY TABLESPACE temp;

GRANT CREATE SESSION, DELETE ANY TABLE, INSERT ANY TABLE, SELECT ANY TABLE, UPDATE ANY TABLE, SELECT ANY SEQUENCE TO usr_srv;
GRANT CREATE SESSION, DELETE ANY TABLE, INSERT ANY TABLE, SELECT ANY TABLE, UPDATE ANY TABLE, SELECT ANY SEQUENCE TO usr_web;
```

::: noteclassic
Table restoration and upgrade should be performed by the database owner.
:::

After creating the users, proceed to creating synonyms.

[comment]: # ({/2b087e5a-4e42615b})

[comment]: # ({2f210836-e9496d48})
#### Generating synonyms

The script below [creates synonyms](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/CREATE-SYNONYM.html#GUID-A806C82F-1171-478E-A910-F9C6C42739B2), so that `usr_srv` and `usr_web` can access tables in the `usr_owner` schema without specifying the schema explicitly.

```sql
BEGIN
FOR x IN (SELECT owner,table_name FROM all_tables WHERE owner ='usr_owner')
LOOP
  EXECUTE IMMEDIATE 'CREATE OR REPLACE SYNONYM usr_srv.'|| x.table_name ||' FOR '||x.owner||'.'|| x.table_name;
  EXECUTE IMMEDIATE 'CREATE OR REPLACE SYNONYM usr_web.'|| x.table_name ||' FOR '||x.owner||'.'|| x.table_name;
END LOOP;
END;
/
```

::: noteimportant
This script should be run each time after the Zabbix database structure is created or changed (for example, after upgrading Zabbix, if some tables were created or renamed).
:::

[comment]: # ({/2f210836-e9496d48})
