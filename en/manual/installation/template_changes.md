[comment]: # ({40beb623-0a5cc230})
# 10 Template changes

This page lists all changes to the stock templates that are shipped with Zabbix.

Upgrading to the latest Zabbix version will not automatically upgrade the templates used.
It is suggested to modify the templates in existing installations by downloading the latest templates from the [Zabbix Git repository](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates) and [importing](/manual/xml_export_import/templates#importing) them manually into Zabbix.

If templates with the same names already exist, the *Delete missing* options should be checked when importing to achieve a clean import.
This way, the old items that are no longer in the updated template will be removed (note that it will mean losing history of these old items).

::: noteclassic
Please be informed that since Zabbix 6.0, all templates follow an updated format, which may impact the import of pre-6.0 templates. For more information, see [Template changes in 6.0](https://www.zabbix.com/documentation/6.0/en/manual/installation/template_changes#updated-template-format).
:::

[comment]: # ({/40beb623-0a5cc230})

[comment]: # ({1944ecf3-94950308})
## Changes in 7.0.0

[comment]: # ({/1944ecf3-94950308})

[comment]: # ({1a693c05-6823b98b})
#### New templates

-   [Website by Browser](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/website_browser?at=refs%2Fheads%2Frelease%2F7.0) template has been added for monitoring complex websites and web applications.

[comment]: # ({/1a693c05-6823b98b})

[comment]: # ({b157a2db-651539db})
#### Updated templates

-   [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0),
    [Remote Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server_remote?at=refs%2Fheads%2Frelease%2F7.0),
    [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0), and
    [Remote Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy_remote?at=refs%2Fheads%2Frelease%2F7.0) templates have been updated according to the [changes](/manual/introduction/whatsnew700#concurrency-in-network-discovery) in network discovery.
    The item/trigger for monitoring the discoverer process (now removed) have been replaced by items/triggers to measure the process utilization of discovery manager and discovery worker respectively.
    A new internal item has been added for monitoring the discovery queue.
-   [MongoDB node by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mongodb?at=refs%2Fheads%2Frelease%2F7.0)
    template item type of `mongodb.version` has been changed from Dependent item to Zabbix agent.
-   [Oracle by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_agent2?at=refs%2Fheads%2Frelease%2F7.0)
    template item type of `oracle.version` has been changed from Dependent item to Zabbix agent.
-   All templates containing dashboard widgets have been updated according to the [Communication framework for widgets](/manual/introduction/whatsnew700#communication-framework-for-widgets) feature.
    [Template dashboard widget](/manual/xml_export_import/templates#template-dashboard-widgets) elements have been updated to reflect widget field changes in template dashboards.
-   [Azure by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0)
    template has been updated according to the [changes](/manual/introduction/whatsnew700#item-history-and-plain-text) to the *Plain text* widget.
    The [template dashboard widget](/manual/xml_export_import/templates#template-dashboard-widgets) `name` and `fields` elements have been updated to reflect the replacement of the *Plain text* widget with the *Item history* widget.

[comment]: # ({/b157a2db-651539db})

[comment]: # ({adc3a4ae-f98e58c2})
## Changes in 7.0.1

[comment]: # ({/adc3a4ae-f98e58c2})

[comment]: # ({3322ae67-fe3d6906})
#### New templates

-   [Azure VM Scale Set by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0), a supplement to the Azure by HTTP template set.
-   [Jira Data Center by JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/jira_datacenter_jmx?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring Jira Data Center health.

[comment]: # ({/3322ae67-fe3d6906})

[comment]: # ({ce1d900c-642a4671})
#### Updated templates

The templates [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0), [Remote Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server_remote?at=refs%2Fheads%2Frelease%2F7.0), [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0), and [Remote Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy_remote?at=refs%2Fheads%2Frelease%2F7.0) have been updated for improved visual representation by transferring item data visualizations from graphs to dashboard widgets and regrouping the displayed metrics.

[comment]: # ({/ce1d900c-642a4671})

[comment]: # ({5b38b405-247c5de7})
## Changes in 7.0.2

[comment]: # ({/5b38b405-247c5de7})

[comment]: # ({fb597954-4f880b82})
#### New templates

-   [AWS Lambda by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/AWS/aws_function_lambda_http?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring AWS Lambda metrics.

[comment]: # ({/fb597954-4f880b82})

[comment]: # ({554d18ec-84965674})
## Changes in 7.0.4

[comment]: # ({/554d18ec-84965674})

[comment]: # ({d2b5f256-c263e18c})
#### New templates

-   [GitHub repository by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/github_http?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring GitHub repositories.
-   [Microsoft 365 reports by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/ms365_http?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring Microsoft 365 services.

[comment]: # ({/d2b5f256-c263e18c})

[comment]: # ({29b8e034-0d23e798})
#### Updated templates

The templates within the [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware?at=refs%2Fheads%2Frelease%2F7.0) and [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn?at=refs%2Fheads%2Frelease%2F7.0) template sets have been updated and supplemented with several improvements including the following:

-   new LLD rules "VMware overall health discovery" and "VMware alarm discovery", as well as new dashboards for all VMware templates;
-   new items about network statistics - as part of the VMware Hypervisor template;
-   new items for getting information about snapshots and triggers for free disk space, as well as an update for the trigger “VM has been restarted” - as part of the VMware Guest template.

[comment]: # ({/29b8e034-0d23e798})

[comment]: # ({5c0e2159-fc787d58})
## Changes in 7.0.5

[comment]: # ({/5c0e2159-fc787d58})

[comment]: # ({34652d36-36c1f0ac})
#### New templates

-   [Huawei OceanStor V6 by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/san/huawei_oceanstor_v6_snmp/README.md?at=release%2F7.0), a template for monitoring SAN Huawei OceanStor V6.

[comment]: # ({/34652d36-36c1f0ac})

[comment]: # ({71ecc911-fc1af4c6})
#### Updated templates

-   In all [APC templates](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/power/apc?at=refs%2Fheads%2Frelease%2F7.0), the discovery rule for external defective battery packs has been supplemented with a filter to avoid creating unsupported items.
-   In the templates [MSSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) and [MSSQL by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc?at=refs%2Fheads%2Frelease%2F7.0), a timeout has been added and certain item keys have been adjusted to increase monitoring stability.

[comment]: # ({/71ecc911-fc1af4c6})

[comment]: # ({a0e25058-74a04b2b})
## Changes in 7.0.6

[comment]: # ({/a0e25058-74a04b2b})

[comment]: # ({7618cd22-2f61b4ac})
#### New templates

-   [Nutanix Prism Element by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/nutanix_http/README.md?at=release%2F7.0), a template set that also includes the templates *Nutanix Cluster Prism Element by HTTP* and *Nutanix Host Prism Element by HTTP*.

In addition, a number of active agent templates have been added for LAMP stack monitoring:

-   [Apache by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_agent_active/README.md?at=release%2F7.0)
-   [MySQL by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=release%2F7.0)
-   [MySQL by Zabbix agent 2 active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=release%2F7.0)
-   [Nginx by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/nginx_agent_active/README.md?at=release%2F7.0)
-   [PHP-FPM by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/php-fpm_agent_active/README.md?at=release%2F7.0)
-   [PostgreSQL by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent_active/README.md?at=release%2F7.0)
-   [PostgreSQL by Zabbix agent 2 active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2_active/README.md?at=release%2F7.0)

[comment]: # ({/7618cd22-2f61b4ac})

[comment]: # ({44b2ea3f-40c0b78a})
#### Updated templates

-   The template *VMware Hypervisor* within the [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware/README.md?at=release%2F7.0) and [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn/README.md?at=release%2F7.0) template sets has been updated with the option to be used as a standalone template.
-   [Proxmox VE by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/proxmox/README.md?at=refs%2Fheads%2Frelease%2F7.0) has been updated with new items and trigger prototypes for disk space usage in LXC containers.
- In the template [MSSQL by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc?at=refs%2Fheads%2Frelease%2F7.0), the performance counter query has been updated to improve data retrieval. Both *MSSQL by ODBC* and [MSSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) template documentation has been reviewed and updated.

[comment]: # ({/44b2ea3f-40c0b78a})

[comment]: # ({805545f4-3bdbef78})
## Changes in 7.0.7

[comment]: # ({/805545f4-3bdbef78})

[comment]: # ({af53e80d-5c085323})
#### Updated templates

-   All templates have been updated to reintroduce trigger name prefixes that were removed in Zabbix 7.0.0.

[comment]: # ({/af53e80d-5c085323})

[comment]: # ({d8745cc7-ff1602a9})
## Changes in 7.0.8

[comment]: # ({/d8745cc7-ff1602a9})

[comment]: # ({e57aa550-3f698ec0})
#### New templates

-   [Juniper MX by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/juniper_mx_snmp?at=refs%2Fheads%2Frelease%2F7.0), a template for the Juniper MX Series.

[comment]: # ({/e57aa550-3f698ec0})

[comment]: # ({1a1894bd-37da737e})
## Changes in 7.0.10

[comment]: # ({/1a1894bd-37da737e})

[comment]: # ({63f81ff8-55965a5c})
#### New templates

-   The [Azure by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) template set has been supplemented with the template *Azure SQL Managed Instance by HTTP*.
-   [Palo Alto PA-440 by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/paloalto/paloalto_pa440?at=refs%2Fheads%2Frelease%2F7.0), a template that uses script items to collect metrics using the PAN-OS XML API.

[comment]: # ({/63f81ff8-55965a5c})

[comment]: # ({ca855228-657bae77})
#### Updated templates

-   All [Dell HTTP and SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/server/dell?at=refs%2Fheads%2Frelease%2F7.0) templates have been updated with improvements, including fixes for items, macros, and scripts.
-   The templates [MSSQL by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc?at=refs%2Fheads%2Frelease%2F7.0) and [MSSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) have been updated with filters to include or exclude discovered quorum members by name as well as a service filter that allows filtering by cluster name to exclude empty clusters. Please see [Breaking changes](/manual/installation/upgrade_notes_7010#mssql-zabbix-agent-2-plugin-update) for additional information on *MSSQL by Zabbix agent 2*.

[comment]: # ({/ca855228-657bae77})

[comment]: # ({47cb92a5-2e63dfa6})
## Changes in 7.0.11

[comment]: # ({/47cb92a5-2e63dfa6})

[comment]: # ({d164e37c-aea3c067})
#### New templates

-   The [Azure by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) template set has been supplemented with the template *Azure Microsoft SQL DTU Database by HTTP*.
-   The template set [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0) has been supplemented with the templates *Zabbix server health by Zabbix agent*, *Zabbix server health by Zabbix agent active*, and [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0) - with *Zabbix proxy health by Zabbix agent* and *Zabbix proxy health by Zabbix agent active*, enabling the monitoring of internal Zabbix metrics via Zabbix agent.

[comment]: # ({/d164e37c-aea3c067})

[comment]: # ({3a9355c6-e1ccd73a})
#### Updated templates

-   The templates within the [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware/README.md?at=release%2F7.0) and [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn/README.md?at=release%2F7.0) template sets have been updated with fixes for datastore item prototypes. In the template *VMware Guest*, an incorrect preprocessing multiplier has been fixed in the item for virtual machine network utilization, and a problem has been fixed in the discovery rule for mounted filesystems.

[comment]: # ({/3a9355c6-e1ccd73a})

[comment]: # ({373c8924-31c5c9c3})
## Changes in 7.0.12

[comment]: # ({/373c8924-31c5c9c3})

[comment]: # ({2e917711-d6bc78a2})
#### New templates

-   [Pure Storage FlashArray v1 and v2 by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/san/pure_storage_flasharray/README.md?at=release%2F7.0), a template set for monitoring Pure Storage FlashArray systems.

[comment]: # ({/2e917711-d6bc78a2})

[comment]: # ({d1d0651b-62241cc2})
#### Updated templates

-   [MySQL by Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL by Zabbix agent 2 active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0), and [MySQL by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0) have been updated with a fix for the buffer pool efficiency formula.
-   In the template [MSSQL by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0), the item "Get last backup" has been updated to exclude non-existing databases from the query.

[comment]: # ({/d1d0651b-62241cc2})

[comment]: # ({cd81b3ce-891e0e4d})
## Changes in 7.0.13

[comment]: # ({/cd81b3ce-891e0e4d})

[comment]: # ({3e992da6-3bfe440f})
#### New templates

-   The [Azure by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) template set has been supplemented with the template *Azure Backup Jobs by HTTP*.

[comment]: # ({/3e992da6-3bfe440f})

[comment]: # ({cb9af73c-43c3da9b})
#### Updated templates

-   [PostgreSQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0) has been updated for compatibility with PostgreSQL 17 and now uses the new `pg_stat_checkpointer` system view for checkpoint statistics (previously `pg_stat_bgwriter`).

[comment]: # ({/cb9af73c-43c3da9b})

[comment]: # ({40327fb3-685a2b34})
## Changes in 7.0.14

[comment]: # ({/40327fb3-685a2b34})

[comment]: # ({e1ee2c1f-8d5c85a4})
#### Updated templates

-   [Oracle by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_odbc?at=refs%2Fheads%2Frelease%2F7.0) and [Oracle by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_agent2?at=refs%2Fheads%2Frelease%2F7.0) have been updated to query PDB and tablespace statistics using the container ID instead of the container name.

[comment]: # ({/e1ee2c1f-8d5c85a4})

[comment]: # ({5d14a3bb-6b3e6e44})
## Changes in 7.0.17

[comment]: # ({/5d14a3bb-6b3e6e44})

[comment]: # ({ea0373da-a8278b7a})
#### New templates

-   [Cisco Secure Firewall Threat Defense by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/cisco/cisco_secure_ftd_http?at=refs%2Fheads%2Frelease%2F7.0), a template providing monitoring capabilities for Cisco Secure Firewall Threat Defense devices using REST API.

[comment]: # ({/ea0373da-a8278b7a})

[comment]: # ({89d739a4-2d4873f6})
#### Updated templates

-   The template *VMware Guest* within the [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware?at=refs%2Fheads%2Frelease%2F7.0) and [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn?at=refs%2Fheads%2Frelease%2F7.0) template sets has been updated with a new item *Boot time*.
    This item now replaces *Uptime of guest OS* in the trigger *VM has been restarted* to avoid false positives after virtual machine migrations, such as vMotion.

[comment]: # ({/89d739a4-2d4873f6})

[comment]: # ({005bfc2b-051e400b})
## Changes in 7.0.18

[comment]: # ({/005bfc2b-051e400b})

[comment]: # ({d7fa6fcf-5bc8d386})
#### New templates

-   The [AWS by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/AWS/aws_http?at=refs%2Fheads%2Frelease%2F7.0) template set has been supplemented with the template *AWS Backup Vault by HTTP*.

[comment]: # ({/d7fa6fcf-5bc8d386})

[comment]: # ({d9394500-dafe8664})
## Changes in 7.0.19

[comment]: # ({/d9394500-dafe8664})

[comment]: # ({ca443842-8acab2a9})
#### New templates

-   [Aruba CX 8300s by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/aruba/aruba_cx8300s_snmp/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template providing SNMP-based monitoring for the Aruba CX 8300 switch series.
-   [Ciena 3906 by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ciena/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring Ciena 3906 devices.
-   [Vyatta Virtual Router by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/vyatta_virtual_router?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring the Vyatta 1908e virtual router.

[comment]: # ({/ca443842-8acab2a9})

[comment]: # ({c94193ea-5987f74b})
#### Updated templates

-   [Huawei OceanStor Dorado by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/san/huawei_dorado_snmp?at=refs%2Fheads%2Frelease%2F7.0) has been updated with details on device coverage.
-   The template sets [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0) and [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0) have been updated with extended preprocessor throughput monitoring capabilities.

[comment]: # ({/c94193ea-5987f74b})

[comment]: # ({32ced93f-ad8a5fe3})
## Changes in 7.0.20

[comment]: # ({/32ced93f-ad8a5fe3})

[comment]: # ({935dd01d-60bc8ba7})
#### New templates

-   [Stormshield SNS by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/stormshield_sns/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring Stormshield Network Security (SNS) devices via SNMP.

[comment]: # ({/935dd01d-60bc8ba7})

[comment]: # ({df4f4cef-a0d539e0})
## Changes in 7.0.22

[comment]: # ({/df4f4cef-a0d539e0})

[comment]: # ({cb60f66f-461f9dd2})
#### New templates

-   [Ribbon SBC Edge by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ribbon/ribbon_sbc_edge/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring Ribbon SBC Edge (formerly SWe Lite) devices via HTTP.
-   [Ribbon SBC SWe Core by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ribbon/ribbon_sbc_swe_core/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring SBC SWe Core devices via HTTP, and [Ribbon SBC SWe CE by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ribbon/ribbon_sbc_swe_core/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring Ribbon SBC SWe Call Engine (CE) instances via HTTP.
-   [VeloCloud SD-WAN Edge by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/velocloud_http/README.md?at=refs%2Fheads%2Frelease%2F7.0), a template for monitoring VeloCloud SD-WAN Edge devices via HTTP.

[comment]: # ({/cb60f66f-461f9dd2})

[comment]: # ({0450e189-8d712570})
#### Updated templates

-   [MySQL by Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL by Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL by Zabbix agent 2 active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0), and [MySQL by ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0) have been updated to support both `SHOW SLAVE STATUS` (old syntax) and `SHOW REPLICA STATUS` (new syntax).
-   [VeloCloud SD-WAN by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/velocloud_http/README.md?at=refs%2Fheads%2Frelease%2F7.0), previously *VMWare SD-WAN VeloCloud by HTTP*, has been renamed and updated to align with the latest VeloCloud SD-WAN platform.

[comment]: # ({/0450e189-8d712570})

[comment]: # ({f6765b5d-c83a591e})
## Changes in 7.0.23

[comment]: # ({/f6765b5d-c83a591e})

[comment]: # ({c28a27e7-8787080b})
#### Updated templates

-   [Ciena 3906 by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ciena?at=refs%2Fheads%2Frelease%2F7.0) has been updated to include filesystem and CPU load items.
-   [Vyatta Virtual Router by SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/vyatta_virtual_router?at=refs%2Fheads%2Frelease%2F7.0) has been updated with new OID items and dashboard enhancements.

[comment]: # ({/c28a27e7-8787080b})
