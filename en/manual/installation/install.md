[comment]: # ({af2eaf2f-af2eaf2f})
# 3 Installation from sources

You can get the very latest version of Zabbix by compiling it from the
sources.

A step-by-step tutorial for installing Zabbix from the sources is
provided here.

[comment]: # ({/af2eaf2f-af2eaf2f})

[comment]: # ({a81f3302-0040d992})
#### Installing Zabbix daemons

[comment]: # ({/a81f3302-0040d992})

[comment]: # ({2e98ce22-8cc2c1b1})
##### 1 Download the source archive

Go to the [Zabbix download page](http://www.zabbix.com/download_sources#70LTS)
and download the source archive. Once downloaded, extract the sources,
by running:

    tar -zxvf zabbix-7.0.0.tar.gz

::: notetip
Enter the correct Zabbix version in the command. It must
match the name of the downloaded archive.
:::

[comment]: # ({/2e98ce22-8cc2c1b1})

[comment]: # ({65663a59-87e1101d})
##### 2 Create user account

All Zabbix daemon processes run under unprivileged system users. 
If a Zabbix daemon is started from an unprivileged user account, it will continue running as that user.

In the default configuration, if a daemon is started as `root`, it will switch to the `zabbix` user account, which must be present.
To create a `zabbix` system user and group, run the commands listed below.

RedHat-based system:

    groupadd --system zabbix
    useradd --system -g zabbix -d /usr/lib/zabbix -s /sbin/nologin -c "Zabbix Monitoring System" zabbix

Debian-based system:

    addgroup --system --quiet zabbix
    adduser --quiet --system --disabled-login --ingroup zabbix --home /var/lib/zabbix --no-create-home zabbix

There is no need to create a separate user account for Zabbix frontend.

###### Security recommendation

If the Zabbix [server](/manual/concepts/server) and [agent](/manual/concepts/agent) run on the same machine, it is recommended to run them under **separate user accounts**.
Running both as the same user allows the agent to access the server's configuration file, which could expose sensitive information—such as the database password—to any Admin-level user in Zabbix.

::: noteimportant
Running Zabbix as `root`, `bin`, or any other account with special rights is a security risk. 
:::

###### Home directory (optional)

Zabbix processes do not require a home directory, so creating one is generally not recommended.
However, if you need functionality that requires a home directory (for example, storing MySQL credentials in $HOME/.my.cnf), you can create it using the commands listed below. 

On RedHat-based systems, run:

    mkdir -m u=rwx,g=rwx,o= -p /usr/lib/zabbix
    chown zabbix:zabbix /usr/lib/zabbix

On Debian-based systems, run:

    mkdir -m u=rwx,g=rwx,o= -p /var/lib/zabbix
    chown zabbix:zabbix /var/lib/zabbix

[comment]: # ({/65663a59-87e1101d})

[comment]: # ({06256db0-06256db0})
##### 3 Create Zabbix database

For Zabbix [server](/manual/concepts/server) and
[proxy](/manual/concepts/proxy) daemons, as well as Zabbix frontend, a
database is required. It is not needed to run Zabbix
[agent](/manual/concepts/agent).

SQL [scripts are provided](/manual/appendix/install/db_scripts) for
creating database schema and inserting the dataset. Zabbix proxy
database needs only the schema while Zabbix server database requires
also the dataset on top of the schema.

Having created a Zabbix database, proceed to the following steps of
compiling Zabbix.

[comment]: # ({/06256db0-06256db0})

[comment]: # ({d213eab0-8ff1b41c})
##### 4 Configure the sources

C99 with GNU extensions is required for building Zabbix server, Zabbix proxy or Zabbix agent.
This version can be explicitly specified by setting CFLAGS="-std=gnu99":

    export CFLAGS="-std=gnu99"

::: noteclassic
If installing from [Zabbix Git repository](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse),
it is required to run first:

`./bootstrap.sh`
:::

When configuring the sources for a Zabbix server or proxy, you must
specify the database type to be used. Only one database type can be
compiled with a server or proxy process at a time.

To see all of the supported configuration options, inside the extracted
Zabbix source directory run:

    ./configure --help

To configure the sources for a Zabbix server and agent, you may run
something like:

    ./configure --enable-server --enable-agent --with-mysql --enable-ipv6 --with-net-snmp --with-libcurl --with-libxml2 --with-openipmi --with-ares

To configure the sources for a Zabbix server (with PostgreSQL etc.), you
may run:

    ./configure --enable-server --with-postgresql --with-net-snmp

To configure the sources for a Zabbix proxy (with SQLite etc.), you may
run:

    ./configure --prefix=/usr --enable-proxy --with-net-snmp --with-sqlite3 --with-ssh2

To configure the sources for a Zabbix agent, you may run:

    ./configure --enable-agent

or, for Zabbix agent 2:

    ./configure --enable-agent2

::: noteclassic
A [supported Go version](/manual/installation/requirements#agent-2) must be installed to build Zabbix agent 2.
:::

Notes on compilation options:

-   `--enable-agent` - compiles Zabbix agent, as well as [Zabbix get](/manual/concepts/get) and [Zabbix sender](/manual/concepts/sender) command-line utilities.
-   `--with-libcurl` - required for virtual machine monitoring, SMTP authentication, and `web.page.*` [Zabbix agent items](/manual/config/items/itemtypes/zabbix_agent). See also: [Requirements](/manual/installation/requirements#serverproxy) (libcurl).
-   `--with-libxml2` - required for virtual machine monitoring.
-   `--with-libpcre[=DIR]` - Zabbix always compiles with the PCRE library; this option only allows to specify a custom PCRE installation path.
-   `--with-mysql=/path/to/mysql_config` - specifies the path to a particular MySQL client library configuration. Useful when multiple versions of MySQL or MariaDB are installed.
-   `--with-oracle` - specifies the location of the Oracle Call Interface (OCI) API.
-   `--enable-static` - statically links libraries (not supported on [Solaris](https://docs.oracle.com/cd/E18659_01/html/821-1383/bkajp.html)). Use this if you plan to distribute compiled binaries to systems without the required libraries. Not recommended when building Zabbix server. To build the server statically, a static version of every external library is required. The configure script does not check for this automatically.
-   `--with-stacksize=<value>` - sets the per-thread stack size in kilobytes (e.g., `--with-stacksize=512`). You can increase this value if Zabbix crashes or freezes due to stack overflows (e.g., during [preprocessing](/manual/config/items/preprocessing) on systems with low default thread stack limits).

::: noteimportant
If `./configure` fails due to missing libraries or other issues, please check the `config.log` file for detailed error information.

For example, if `libssl` is missing, the immediate error message may be misleading:

    checking for main in -lmysqlclient... no
    configure: error: Not found mysqlclient library

In this case, `config.log` reveals the actual cause:

    /usr/bin/ld: cannot find -lssl
    /usr/bin/ld: cannot find -lcrypto

:::

See also:

-   [Compiling Zabbix with encryption support](/manual/encryption#compiling_zabbix_with_encryption_support)
-   Known [compilation issues](/manual/installation/known_issues/compilation_issues)

[comment]: # ({/d213eab0-8ff1b41c})

[comment]: # ({1d0f465e-08edd3dc})
##### 5 Make and install everything

::: noteclassic
If installing from [Zabbix Git repository](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse),
it is required to run first:

`$ make dbschema` 
:::

    make install

This step should be run as a user with sufficient permissions (commonly
'root', or by using `sudo`).

Running `make install` will by default install the daemon binaries
(zabbix\_server, zabbix\_agentd, zabbix\_proxy) in /usr/local/sbin and
the client binaries (zabbix\_get, zabbix\_sender) in /usr/local/bin.

::: noteclassic
To specify a different location than /usr/local, use a
--prefix key in the previous step of configuring sources, for example
--prefix=/home/zabbix. In this case daemon binaries will be installed
under <prefix>/sbin, while utilities under <prefix>/bin. Man
pages will be installed under <prefix>/share.
:::

[comment]: # ({/1d0f465e-08edd3dc})

[comment]: # ({f36d53db-112b74f7})
##### 6 Review and edit configuration files

-   edit the Zabbix agent configuration file
    **/usr/local/etc/zabbix\_agentd.conf**

You need to configure this file for every host with zabbix\_agentd
installed.

You must specify the Zabbix server **IP address** in the file.
Connections from other hosts will be denied.

-   edit the Zabbix server configuration file
    **/usr/local/etc/zabbix\_server.conf**

You must specify the database name, user and password (if using any).

The rest of the parameters will suit you with their defaults if you have
a small installation (up to ten monitored hosts). You should change the
default parameters if you want to maximize the performance of Zabbix
server (or proxy) though.

-   if you have installed a Zabbix proxy, edit the proxy configuration
    file **/usr/local/etc/zabbix\_proxy.conf**

You must specify the server IP address and proxy hostname (must be known
to the server), as well as the database name, user and password (if
using any).

::: noteclassic
With SQLite the full path to database file must be
specified; DB user and password are not required.
:::

[comment]: # ({/f36d53db-112b74f7})

[comment]: # ({67632a65-bbdd82ac})
##### 7 Start up the daemons

Run zabbix\_server on the server side.

    zabbix_server

::: noteclassic
Make sure that your system allows allocation of 36MB (or a
bit more) of shared memory, otherwise the server may not start and you
will see "Cannot allocate shared memory for <type of cache>." in
the server log file. This may happen on FreeBSD, Solaris 8.
:::

Run zabbix\_agentd on all the monitored machines.

    zabbix_agentd

::: noteclassic
Make sure that your system allows allocation of 2MB of
shared memory, otherwise the agent may not start and you will see
"Cannot allocate shared memory for collector." in the agent log file.
This may happen on Solaris 8.
:::

If you have installed Zabbix proxy, run zabbix\_proxy.

    zabbix_proxy

[comment]: # ({/67632a65-bbdd82ac})

[comment]: # ({8d29e485-c9f154ca})
#### Installing Zabbix web interface

[comment]: # ({/8d29e485-c9f154ca})

[comment]: # ({7ed89806-ed4e56ce})
##### Copying PHP files

Zabbix frontend is written in PHP, so to run it a PHP supported webserver is needed.
Installation is done by simply copying the PHP files from the ui directory to the webserver HTML documents directory.

Common locations of HTML documents directories for Apache web servers include:

-   /usr/local/apache2/htdocs (default directory when installing Apache from source)
-   /srv/www/htdocs (OpenSUSE, SLES)
-   /var/www/html (Debian, Ubuntu, Fedora, RHEL)

It is suggested to use a subdirectory instead of the HTML root.
To create a subdirectory and copy Zabbix frontend files into it, execute the following commands, replacing the <htdocs> with actual directory:

    mkdir <htdocs>/zabbix
    cd ui
    cp -a . <htdocs>/zabbix

If planning to use any other language than English, see [Installation of additional frontend languages](/manual/appendix/install/locales) for instructions.

[comment]: # ({/7ed89806-ed4e56ce})

[comment]: # ({ae1b267f-63583cbb})
##### Installing frontend

Please see [Web interface installation](/manual/installation/frontend) page for information about Zabbix frontend installation wizard.

[comment]: # ({/ae1b267f-63583cbb})

[comment]: # ({8751cf7f-5ea0c792})
#### Installing Zabbix agent 2 loadable plugins

Installing Zabbix agent 2 loadable plugins is only required if you want to monitor targets not covered by built-in plugins (e.g., MongoDB servers or clusters, PostgreSQL and its forks, etc.).
See the full list of [loadable plugins](/manual/extensions/plugins#loadable-plugins) and [built-in plugins](/manual/extensions/plugins#built-in-plugins).

::: noteimportant
Before installing a plugin, please check its README file.
It may contain specific requirements and installation instructions.
:::

To install from sources, first [download](https://cdn.zabbix.com/zabbix-agent2-plugins/sources/) and extract the loadable plugin source archive.

To compile the plugin, navigate to the extracted plugin directory and run `make`:

    make

::: noteclassic
A [supported Go version](/manual/installation/requirements#agent-2) must be installed to build Zabbix agent 2 loadable plugins.
:::

The plugin executable may be placed anywhere as long as it is loadable by Zabbix agent 2.
Specify the path to the plugin binary in the plugin configuration file, e.g. in postgresql.conf for the [PostgreSQL](/manual/appendix/config/zabbix_agent2_plugins/postgresql_plugin) plugin:

    Plugins.PostgreSQL.System.Path=/path/to/executable/zabbix-agent2-plugin-postgresql

The path to the plugin configuration file must be specified in the Include parameter of the Zabbix agent 2 configuration file:

    Include=/path/to/plugin/configuration/file/postgresql.conf

Proceed to [setup](/manual/extensions/plugins#configuring-plugins) for more details on configuring plugins.

Loadable plugins provided by Zabbix use simple makefiles with the following build targets:

-   `make` - build the plugin
-   `make clean` - delete all files that are created by building the plugin
-   `make check` - run self-tests (requires a real monitoring target, e.g., a PostgreSQL database)
-   `make style` - check Go code style with `golangci-lint`
-   `make format` - format Go code with `go fmt`
-   `make dist` - create a source archive including all dependencies

[comment]: # ({/8751cf7f-5ea0c792})

[comment]: # ({89172f94-1a519c06})
#### Installing Java gateway

It is required to install Java gateway only if you want to monitor JMX
applications. Java gateway is lightweight and does not require a
database.

To install from sources, first
[download](/manual/installation/install#download_the_source_archive) and
extract the source archive.

To compile Java gateway, run the `./configure` script with
`--enable-java` option. It is advisable that you specify the `--prefix`
option to request installation path other than the default /usr/local,
because installing Java gateway will create a whole directory tree, not
just a single executable.

    ./configure --enable-java --prefix=$PREFIX

To compile and package Java gateway into a JAR file, run `make`. Note
that for this step you will need `javac` and `jar` executables in your
path.

    make

Now you have a zabbix-java-gateway-$VERSION.jar file in
src/zabbix\_java/bin. If you are comfortable with running Java gateway
from src/zabbix\_java in the distribution directory, then you can
proceed to instructions for configuring and running [Java
gateway](/manual/java/from_sources#overview-of-files).
Otherwise, make sure you have enough privileges and run `make install`.

    make install

Proceed to [setup](/manual/concepts/java/from_sources) for more details
on configuring and running Java gateway.

[comment]: # ({/89172f94-1a519c06})

[comment]: # ({c3742e63-76c01064})
#### Installing Zabbix web service

Installing Zabbix web service is only required if you want to use
[scheduled
reports](/manual/web_interface/frontend_sections/reports/scheduled).

To install from sources, first
[download](/manual/installation/install#download_the_source_archive) and
extract the source archive.

To compile Zabbix web service, run the `./configure` script with
`--enable-webservice` option.

::: noteclassic
A [supported Go version](/manual/installation/requirements#agent-2) must be installed to build Zabbix web service.
:::

Run zabbix\_web\_service on the machine, where the web service is installed:

    zabbix_web_service

Proceed to [setup](/manual/appendix/install/web_service) for more details
on configuring Scheduled reports generation.

[comment]: # ({/c3742e63-76c01064})


