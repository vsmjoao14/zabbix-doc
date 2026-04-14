[comment]: # ({3dc45cb1-08919cab})
# 27 What's new in Zabbix 7.0.22

See [breaking changes](/manual/installation/upgrade_notes_7022#breaking-changes) for this version.

[comment]: # ({/3dc45cb1-08919cab})

[comment]: # ({d8a42b4e-5043ac55})
#### TimescaleDB 2.23 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for TimescaleDB is now 2.23.X.

[comment]: # ({/d8a42b4e-5043ac55})

[comment]: # ({08dfa287-7c6a6734})
#### MySQL 9.5 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for MySQL is now 9.5.X.

[comment]: # ({/08dfa287-7c6a6734})

[comment]: # ({703d5516-6c32eb93})
#### Expanded command-line parameters for agent MSI installer packages

Zabbix agent MSI installer packages (for both Zabbix agent and Zabbix agent 2) now support the following parameters when performing an [installation from the command line](/manual/installation/install_from_packages/win_msi#installation-from-command-line):

-   `HOSTNAMEITEM` - specifies the Zabbix agent item used to obtain the host name
-   `UNSAFEUSERPARAMETERS` - allows all characters (e.g., \ ' " ` * ?) to be passed in arguments to user-defined parameters
-   `STARTAGENTS` - specifies the number of pre-forked `zabbix_agentd` instances that process passive checks
-   `DONOTSTART` - prevents the MSI installer from starting the Zabbix agent service
-   `SOURCEIP` - specifies the source IP address for outgoing connections to the Zabbix server/proxy, or for connections made when executing certain items (e.g., `web.page.get`, `net.tcp.port`)

[comment]: # ({/703d5516-6c32eb93})

[comment]: # ({6cdcedf9-38f27304})
#### Maximum timeout for ICMP ping items

A hardcoded maximum possible timeout of 600 seconds is now applied to [icmpping*](/manual/config/items/itemtypes/simple_checks#icmp-pings) items.

[comment]: # ({/6cdcedf9-38f27304})

[comment]: # ({7cb85670-8b3f0169})
#### Templates

For changes to existing templates and information on new templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.22).

[comment]: # ({/7cb85670-8b3f0169})
