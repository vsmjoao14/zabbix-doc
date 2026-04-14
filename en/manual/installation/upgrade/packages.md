[comment]: # ({372d583f-490a37c2})
# 2 Upgrade from packages

[comment]: # ({/372d583f-490a37c2})

[comment]: # ({0a98b19f-0fa07e9f})
#### Overview

This section provides the steps required for a successful [upgrade](/manual/installation/upgrade) using official RPM and DEB packages provided by Zabbix for:

-   [Red Hat Enterprise Linux](/manual/installation/upgrade/packages/rhel)
-   [Debian/Ubuntu](/manual/installation/upgrade/packages/debian_ubuntu)

[comment]: # ({/0a98b19f-0fa07e9f})

[comment]: # ({693bdbfe-69a2013d})
##### Zabbix packages from OS repositories

Some OS distributions (in particular, Debian-based distributions) provide their own Zabbix packages.
These packages **are not supported by Zabbix** and may be outdated or missing the latest features and bug fixes.
It is recommended to use only official packages from the [Zabbix Official Repository](https://repo.zabbix.com/).

If you are upgrading from packages provided by OS distributions (or had them installed at some point), follow this procedure to switch to official Zabbix packages:

1.  Uninstall the old packages.
2.  Check for and remove any leftover files from the old installation.
3.  Install the official Zabbix packages following [installation instructions](https://www.zabbix.com/download) provided by Zabbix.

Do not perform a direct upgrade, as this may result in a broken installation.

[comment]: # ({/693bdbfe-69a2013d})
