[comment]: # ({68c88a1c-68c88a1c})
# 14 ODBC monitoring

[comment]: # ({/68c88a1c-68c88a1c})

[comment]: # ({3fce4dab-b5170fd3})
#### Overview

ODBC monitoring corresponds to the **Database monitor** item type in the Zabbix frontend.

ODBC is a C programming language middle-ware API for accessing database management systems (DBMS).
The ODBC concept was developed by Microsoft and later ported to other platforms.

Zabbix may query any database, which is supported by ODBC.
To do that, Zabbix does not directly connect to the databases, but uses the ODBC interface and drivers set up in ODBC.
This allows for more efficient monitoring of different databases for multiple purposes (for example, checking specific database queues, usage statistics, etc.).

Zabbix supports unixODBC, which is one of the most commonly used open source ODBC API implementations.

::: noteimportant
See also: [known issues](/manual/installation/known_issues#odbc_checks) for ODBC checks.
:::

[comment]: # ({/3fce4dab-b5170fd3})

[comment]: # ({d01ad0be-bf6fd8ba})
#### Installing unixODBC

The suggested way of installing unixODBC is to use the Linux operating system default package repositories.
In the most popular Linux distributions, unixODBC is included in the package repository by default.
If packages are not available, the source files can be obtained at the unixODBC homepage: <http://www.unixodbc.org/download.html>.

To install unixODBC, use the package manager for the system of your choice:

```bash
# For Ubuntu/Debian systems:
apt install unixodbc unixodbc-dev

# For RedHat/Fedora-based systems:
dnf install unixODBC unixODBC-devel

# For SUSE-based systems:
zypper in unixODBC-devel
```

::: noteimportant
The `unixodbc-dev` or `unixODBC-devel` package is necessary to compile Zabbix with unixODBC support.
To enable ODBC support, Zabbix should be compiled with the following [configuration option](/manual/installation/install#configure-the-sources):
<br><br>

    --with-unixodbc[=ARG] # Use ODBC driver against unixODBC package.

:::

[comment]: # ({/d01ad0be-bf6fd8ba})

[comment]: # ({07af6a39-eea09ed7})
#### Installing unixODBC drivers

The unixODBC database driver should be installed for the database that will be monitored.
For a list of supported databases and drivers, see the unixODBC homepage: <http://www.unixodbc.org/drivers.html>.

::: noteclassic
In some Linux distributions, database drivers are included in package repositories.
:::

[comment]: # ({/07af6a39-eea09ed7})

[comment]: # ({d49fdb52-e1911043})
##### MySQL

To install the MySQL unixODBC database driver, use the package manager for the system of your choice:

```bash
# For Ubuntu/Debian systems:
apt install odbc-mariadb

# For RedHat/Fedora-based systems:
dnf install mariadb-connector-odbc

# For SUSE-based systems:
zypper install mariadb-connector-odbc
```

To install the database driver without a package manager, please refer to [MySQL documentation](https://dev.mysql.com/downloads/connector/odbc/) for `mysql-connector-odbc`, or [MariaDB documentation](https://mariadb.com/kb/en/mariadb-connector-odbc/) for `mariadb-connector-odbc`.

[comment]: # ({/d49fdb52-e1911043})

[comment]: # ({1b513583-0842efba})
##### PostgreSQL

To install the PostgreSQL unixODBC database driver, use the package manager for the system of your choice:

```bash
# For Ubuntu/Debian systems:
apt install odbc-postgresql

# For RedHat/Fedora-based systems:
dnf install postgresql-odbc

# For SUSE-based systems:
zypper install psqlODBC
```

To install the database driver without a package manager, please refer to [PostgreSQL documentation](https://www.postgresql.org/download/linux/).

[comment]: # ({/1b513583-0842efba})

[comment]: # ({b4e6cb7e-88097de9})
##### Oracle

To install the unixODBC database driver, please refer to [Oracle documentation](https://www.oracle.com/database/technologies/releasenote-odbc-ic.html).

[comment]: # ({/b4e6cb7e-88097de9})

[comment]: # ({0a04e88d-f1ce859d})
##### MSSQL

To install the MSSQL unixODBC database driver, use the package manager for the system of your choice:

```bash
# For Ubuntu/Debian systems:
apt install tdsodbc

# For RedHat/Fedora-based systems (EPEL packages: https://docs.fedoraproject.org/en-US/epel/):
dnf install epel-release
dnf install freetds

# For SUSE-based systems:
zypper install libtdsodbc0
```

To install the database driver without a package manager, please refer to [FreeTDS user guide](http://www.freetds.org/userguide/).

[comment]: # ({/0a04e88d-f1ce859d})

[comment]: # ({f24fde2e-b15e771b})
#### Configuring unixODBC

To configure unixODBC, you must edit the `odbcinst.ini` and `odbc.ini` files.
You can verify the location of these files by executing the following command:

```bash
odbcinst -j
```

The command result should contain information that is similar to the following:

```bash
unixODBC 2.3.9
DRIVERS............: /etc/odbcinst.ini
SYSTEM DATA SOURCES: /etc/odbc.ini
FILE DATA SOURCES..: /etc/ODBCDataSources
```

[comment]: # ({/f24fde2e-b15e771b})

[comment]: # ({72609b6e-d99c28e7})
##### odbcinst.ini

The `odbcinst.ini` file lists the installed ODBC database drivers.
If `odbcinst.ini` is missing, it is necessary to create it manually.

```ini
[TEST_MYSQL]
Description=ODBC for MySQL
Driver=/usr/lib/libmyodbc5.so
FileUsage=1
```

|Parameter|Description|
|--|--------|
|TEST_MYSQL|Database driver name.|
|Description|Database driver description.|
|Driver|Database driver library location.|
|FileUsage|Determines whether the database driver supports connecting to a database server without the support for accessing local files (0); supports reading data from files (1); supports writing data to files (2).|
|Threading|Thread serialization level. Supported for PostgreSQL.<br>Since 1.6, if the driver manager is built with thread support, you may add another driver entry.|

[comment]: # ({/72609b6e-d99c28e7})

[comment]: # ({f10754c8-207ccff7})
##### odbc.ini

The `odbc.ini` file is used to configure data sources.
Note that the list of supported parameters depends on the database driver (for example, Oracle databases may use ServerName instead of Server, etc.).

```ini
[TEST_MYSQL]
Description=MySQL Test Database
Driver=mysql
Server=127.0.0.1
User=root
Password=
Port=3306
Socket=
Database=zabbix
```

|Parameter|Description|
|--|--------|
|TEST_MYSQL|Data source name (DSN).|
|Description|Data source description.|
|Driver|Database driver name (as specified in `odbcinst.ini`).|
|Server|Database server IP/DNS.|
|User|Database user for connection.|
|Password|Database user password.|
|Port|Database connection port.|
|Socket|Database connection socket.|
|Database|Database name.|

For other possible configuration parameter options, see [MySQL documentation](https://dev.mysql.com/doc/connector-odbc/en/connector-odbc-configuration-connection-parameters.html).

[comment]: # ({/f10754c8-207ccff7})

[comment]: # ({9cc86ee1-fed5e483})

The `odbc.ini` file for PostgreSQL may contain additional parameters:

```ini
[TEST_PSQL]
Description=PostgreSQL Test Database
Driver=postgresql
Username=zbx_test
Password=zabbix
Servername=127.0.0.1
Database=zabbix
Port=5432
ReadOnly=No
Protocol=7.4+
ShowOidColumn=No
FakeOidIndex=No
RowVersioning=No
ShowSystemTables=No
Fetch=Yes
BoolsAsChar=Yes
SSLmode=Require
ConnSettings=
```

|Parameter|Description|
|--|--------|
|ReadOnly|Specifies whether the database connection allows only read operations (`SELECT` queries) and restricts modifications (`INSERT`, `UPDATE`, and `DELETE` statements); useful for scenarios where data should remain unchanged.|
|Protocol|PostgreSQL backend protocol version (ignored when using SSL connections).|
|ShowOidColumn|Specifies whether to include Object ID (OID) in SQLColumns.|
|FakeOidIndex|Specifies whether to create a fake unique index on OID.|
|RowVersioning|Specifies whether to enable applications to detect if data has been modified by other users while you are attempting to update a row. Note that this parameter can speed up the update process, since, to update a row, every single column does not need to be specified in the `WHERE` clause.|
|ShowSystemTables|Specifies whether the database driver should treat system tables as regular tables in SQLTables; useful for accessibility, allowing visibility into system tables.|
|Fetch|Specifies whether the driver should automatically use declare cursor/fetch to handle `SELECT` statements and maintain a cache of 100 rows.|
|BoolsAsChar|Controls the mapping of Boolean types.<br>If set to "Yes", Bools are mapped to `SQL_CHAR`; otherwise, they are mapped to `SQL_BIT`.|
|SSLmode|Specifies the SSL mode for the connection.|
|ConnSettings|Additional settings sent to the backend on connection.|

[comment]: # ({/9cc86ee1-fed5e483})

[comment]: # ({2e87263e-93c68b7f})
##### Testing ODBC connection

To test if the ODBC connection is working successfully, you can use the `isql` utility (included in the `unixODBC` package):

```bash
isql test
+---------------------------------------+
| Connected!                            |
|                                       |
| sql-statement                         |
| help [tablename]                      |
| quit                                  |
|                                       |
+---------------------------------------+
```

[comment]: # ({/2e87263e-93c68b7f})

[comment]: # ({8e5e3daf-ca784f43})
#### Item configuration in Zabbix frontend

Configure a **Database monitoring** [item](/manual/config/items/item#overview).

![](../../../../../assets/en/manual/config/items/itemtypes/db_monitor.png){width="600"}

All mandatory input fields are marked with a red asterisk.

For database monitoring items, you must specify:

|   |   |
|--|--------|
|*Type*|Select "Database monitor" here.|
|*Key*|Enter one of the supported item keys:<br>[**db.odbc.select[]**](#db.odbc.select) - this item returns one value (the first column of the first row of the SQL query result);<br>[**db.odbc.get[]**](#db.odbc.get) - this item returns multiple rows/columns in JSON format;<br>[**db.odbc.discovery[]**](#db.odbc.discovery) - this item returns low-level discovery data.|
|*User name*|Enter the database user name (up to 255 characters).<br>This parameter is optional if the database user name is specified in the `odbc.ini` file.<br>If a connection string is used, and the *User name* field is not empty, then it is appended to the connection string as `UID=<user>`.|
|*Password*|Enter the database user password (up to 255 characters).<br>This parameter is optional if the password is specified in the `odbc.ini` file.<br>If a connection string is used, and the *Password* field is not empty, then it is appended to the connection string as `PWD=<password>`.<br> Since Zabbix 7.0.3, special characters are supported in this field.<br><br>Before Zabbix 7.0.3, if the password contains a semicolon, it should be wrapped in curly brackets, for example, `{P?;)*word}`. After 7.0.3, wrapping the password in this case is still supported, but not required. The password will be appended to connection string after the username as `UID=<username>;PWD={P?;)*word}`. To test the resulting string, you can run the following command:<br>`isql -v -k 'Driver=libmaodbc.so;Database=zabbix;UID=zabbix;PWD={P?;)*word}'`|
|*SQL query*|Enter the SQL query.<br>Note that with `db.odbc.select[]`, the query must return one value only.|
|*Type of information*|Select the type of information that will be returned by the query here.<br>If the type of information is selected incorrectly, the item will become unsupported.|

[comment]: # ({/8e5e3daf-ca784f43})

[comment]: # ({db5ed945-06f9d2eb})
**Important notes**

-   Database monitoring items will become unsupported if no *odbc poller* processes are started in the server or proxy configuration.
    To activate ODBC pollers, set the `StartODBCPollers` parameter in Zabbix [server](/manual/appendix/config/zabbix_server) configuration file or, for checks performed by proxy, in Zabbix [proxy](/manual/appendix/config/zabbix_proxy) configuration file.
-   The *Timeout* parameter value in the [item configuration](/manual/config/items/item#configuration) form is used as the ODBC login timeout and the query execution timeout.
    Note that these timeout settings might be ignored if the installed ODBC driver does not support them.
-   The SQL command must return a result set like any query using the `select` statement.
    The query syntax will depend on the RDBMS which will process them.
    The syntax of request to a storage procedure must be started with the `call` keyword.

[comment]: # ({/db5ed945-06f9d2eb})

[comment]: # ({99bf7f73-0188aaa2})
#### Item key details

Parameters without angle brackets are mandatory. Parameters marked with angle brackets **<** **>** are optional.

[comment]: # ({/99bf7f73-0188aaa2})

[comment]: # ({1a75e5c0-13edfcd4})

##### db.odbc.select[<unique short description>,<dsn>,<connection string>] {#db.odbc.select}

<br>
Returns one value, that is, the first column of the first row of the SQL query result.<br>
Return value: Depending on the SQL query.

Parameters:

-   **unique short description** - a unique short description to identify the item (for use in triggers, etc.);
-   **dsn** - the data source name (as specified in `odbc.ini`);
-   **connection string** - the connection string (may contain driver-specific arguments).

Comments:

-   Although `dsn` and `connection string` are optional parameters, at least one of them is required; if both are defined, `dsn` will be ignored.
-   If a query returns more than one column, only the first column is read. If a query returns more than one line, only the first line is read.

[comment]: # ({/1a75e5c0-13edfcd4})

[comment]: # ({a6ace17e-ebf5d449})

##### db.odbc.get[<unique short description>,<dsn>,<connection string>] {#db.odbc.get}

<br>
Transforms the SQL query result into a JSON array.<br>
Return value: *JSON object*.

Parameters:

-   **unique short description** - a unique short description to identify the item (for use in triggers, etc.);
-   **dsn** - the data source name (as specified in `odbc.ini`);
-   **connection string** - the connection string (may contain driver-specific arguments).

Comments:

-   Although `dsn` and `connection string` are optional parameters, at least one of them is required; if both are defined, `dsn` will be ignored.
-   Multiple rows/columns in JSON format may be returned.
    This item may be used as a master item that collects all data in one system call, while JSONPath preprocessing may be used in dependent items to extract individual values.
    For more information, see an [example](/manual/discovery/low_level_discovery/examples/sql_queries#using-db.odbc.get) of the returned format, used in low-level discovery.

Example:

    # Connection for MySQL ODBC driver 5:
    db.odbc.get[MySQL example,,"Driver=/usr/local/lib/libmyodbc5a.so;Database=master;Server=127.0.0.1;Port=3306"]

[comment]: # ({/a6ace17e-ebf5d449})

[comment]: # ({f6dfe740-c8148c95})

##### db.odbc.discovery[<unique short description>,<dsn>,<connection string>] {#db.odbc.discovery}

<br>
Transforms the SQL query result into a JSON array, used for [low-level discovery](/manual/discovery/low_level_discovery/examples/sql_queries).
The column names from the query result are turned into low-level discovery macro names paired with the discovered field values.
These macros can be used in creating item, trigger, etc. prototypes.<br>
Return value: *JSON object*.

Parameters:

-   **unique short description** - a unique short description to identify the item (for use in triggers, etc.);
-   **dsn** - the data source name (as specified in `odbc.ini`);
-   **connection string** - the connection string (may contain driver-specific arguments).

Comments:

-   Although `dsn` and `connection string` are optional parameters, at least one of them is required; if both are defined, `dsn` will be ignored.

[comment]: # ({/f6dfe740-c8148c95})

[comment]: # ({87547b91-718edfdc})
#### Error messages

ODBC error messages are structured into fields to provide detailed information.
For example, an error message might look like this:

    Cannot execute ODBC query: [SQL_ERROR]:[42601][7][ERROR: syntax error at or near ";"; Error while executing the query]

-   "`Cannot execute ODBC query`" - Zabbix message
-   "`[SQL_ERROR]`" - ODBC return code
-   "`[42601]`" - SQLState
-   "`[7]`" - Native error code
-   "`[ERROR: syntax error at or near ";"; Error while executing the query]`" - Native error message

Note that the error message length is limited to 2048 bytes, so the message can be truncated.
If there is more than one ODBC diagnostic record, Zabbix tries to concatenate them (separated with `|`) as far as the length limit allows.

[comment]: # ({/87547b91-718edfdc})
