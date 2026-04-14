[comment]: # ({8e572e45-8e572e45})
# 9 Web service

[comment]: # ({/8e572e45-8e572e45})

[comment]: # ({cee119a2-cac50ff6})
#### Overview

Zabbix web service is a process that is used for communication with external web services.
Currently, Zabbix web service is used for generating and sending [scheduled reports](/manual/config/reports) with plans to add additional functionality in the future.

Zabbix server connects to the web service via HTTP(S).
Zabbix web service requires [Google Chrome](/manual/installation/requirements#web-service) to be installed on the same host;
on some distributions the service may also work with Chromium (see [known issues](/manual/installation/known_issues#chromium_for_zabbix_web_service_on_ubuntu_20)).

[comment]: # ({/cee119a2-cac50ff6})

[comment]: # ({93b548d8-704910f2})
#### Installation

The official zabbix-web-service package is available in the [Zabbix repository](https://repo.zabbix.com/zabbix/).

To compile Zabbix web service [from sources](/manual/installation/install#installing_zabbix_web_service), specify the `--enable-webservice` configure option.

To configure Zabbix web service, update the [`zabbix_web_service.conf`](/manual/appendix/config/zabbix_web_service) configuration file parameters.

::: noteimportant
It is strongly recommended to set up encryption between Zabbix server and Zabbix web service [using certificates](/manual/encryption/using_certificates).
By default, data transmitted between Zabbix server and Zabbix web service is not encrypted, which can lead to unauthorized access.
:::

[comment]: # ({/93b548d8-704910f2})
