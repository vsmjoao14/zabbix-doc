[comment]: # ({b41f1f26-9d5fef8b})
# 1 Securing MySQL/MariaDB

[comment]: # ({/b41f1f26-9d5fef8b})

[comment]: # ({c0b8383a-b13c92bf})
#### Overview

This section contains best practices for securing a MySQL/MariaDB database.

::: noteclassic
For a basic setup, see the default [MySQL/MariaDB database creation](/manual/appendix/install/db_scripts#mysqlmariadb) instructions, which include creating the 'zabbix' user with full privileges on the Zabbix database.
This user is the database owner that also has the necessary privileges for modifying the database structure when [upgrading](/manual/installation/upgrade) Zabbix.
:::

To improve security, creating additional database roles and users with minimal privileges is recommended.
These roles and users should be configured based on the [principle of least privilege](/manual/best_practices/security/access_control#principle-of-least-privilege),
that is, they should only have privileges that are essential for performing the intended functions.

[comment]: # ({/c0b8383a-b13c92bf})

[comment]: # ({30fb25d8-4286041a})
#### Creating user roles

Create the following roles with the corresponding privileges:

-   **zbx_srv** - role for running Zabbix server and proxy:

```sql
CREATE ROLE 'zbx_srv';
GRANT DELETE, INSERT, SELECT, UPDATE ON zabbix.* TO 'zbx_srv';
FLUSH PRIVILEGES;
```

-   **zbx_web** - role for running Zabbix frontend and API:

```sql
CREATE ROLE 'zbx_web';
GRANT DELETE, INSERT, SELECT, UPDATE ON zabbix.* TO 'zbx_web';
FLUSH PRIVILEGES;
```

-   **zbx_bckp** - role for table backup:

```sql
CREATE ROLE 'zbx_bckp';
GRANT LOCK TABLES, TRIGGER, SELECT ON zabbix.* TO 'zbx_bckp';
GRANT process ON *.* TO 'zbx_bckp';
FLUSH PRIVILEGES;
```

::: noteclassic
Table restoration and upgrade should be performed by the database owner.
:::

-   **zbx_part** - role with a reduced set of privileges for database partitioning;
    note that this role can be created only after the database has been created, as it grants privileges on specific database tables:

```sql
CREATE ROLE 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_uint TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_str TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_text TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.history_log TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.trends TO 'zbx_part';
GRANT SELECT, ALTER, DROP ON zabbix.trends_uint TO 'zbx_part';
-- For MariaDB: skip the next line (GRANT session_variables_admin ON *.* TO 'zbx_part';)
GRANT session_variables_admin ON *.* TO 'zbx_part';
GRANT SELECT ON zabbix.dbversion TO 'zbx_part';
GRANT SELECT, DELETE ON zabbix.housekeeper TO 'zbx_part';
FLUSH PRIVILEGES;
```

After creating roles, they can be assigned to users.

[comment]: # ({/30fb25d8-4286041a})

[comment]: # ({62efa295-bf4c15fa})
#### Assigning user roles

To assign the created user roles, create users and assign the relevant roles to them.
Replace `<user>`, `<host>`, `<role>`, and `<password>` as necessary.

```sql
CREATE USER '<user>'@'<host>' IDENTIFIED BY '<password>';
GRANT '<role>' TO '<user>'@'<host>';
SET DEFAULT ROLE '<role>' TO '<user>'@'<host>';
-- For MariaDB: SET DEFAULT ROLE '<role>' FOR '<user>'@'<host>'
FLUSH PRIVILEGES;
```

For example, to create and assign the role for running Zabbix server and proxy:

```sql
CREATE USER 'usr_srv'@'localhost' IDENTIFIED BY 'password';
GRANT 'zbx_srv' TO 'usr_srv'@'localhost';
SET DEFAULT ROLE ALL TO 'usr_srv'@'localhost';
FLUSH PRIVILEGES;
```

[comment]: # ({/62efa295-bf4c15fa})
