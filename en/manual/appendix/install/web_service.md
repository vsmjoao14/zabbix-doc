[comment]: # ({a12840e4-b19c703a})
# 16 Setting up scheduled reports

[comment]: # ({/a12840e4-b19c703a})

[comment]: # ({0ef5924c-bb42dbf1})
#### Overview

This section provides instructions on installing Zabbix web service and configuring Zabbix to enable generation of [scheduled reports](/manual/config/reports).

[comment]: # ({/0ef5924c-bb42dbf1})

[comment]: # ({391c76df-87c4cf08})
#### Installation

A new [Zabbix web service](/manual/concepts/web_service) process and [Google Chrome browser](/manual/installation/requirements#web-service) should be installed to enable generation of scheduled reports.
The web service may be installed on the same machine where the Zabbix server is installed or on a different machine.
Google Chrome browser should be installed on the same machine, where the web service is installed.

[comment]: # ({/391c76df-87c4cf08})

[comment]: # ({be3c09dc-f2aa9786})
The official zabbix-web-service package is available in the [Zabbix repository](http://repo.zabbix.com/).
Google Chrome browser is not included into these packages and has to be installed separately.

[comment]: # ({/be3c09dc-f2aa9786})

[comment]: # ({781d8beb-b0d2832d})
To compile Zabbix web service from sources, see [Installing Zabbix web service](/manual/installation/install#installing_zabbix_web_service).

After the installation, run zabbix\_web\_service on the machine, where the web service is installed:

```bash
zabbix_web_service
```

[comment]: # ({/781d8beb-b0d2832d})

[comment]: # ({6937df2f-1fd5a212})
#### Configuration

To ensure proper communication between all elements involved make sure server configuration file and frontend configuration parameters are properly configured.

[comment]: # ({/6937df2f-1fd5a212})

[comment]: # ({14af0536-064f3be0})
##### Zabbix server

The following parameters in Zabbix server configuration file need to be updated: *WebServiceURL* and *StartReportWriters*.

**WebServiceURL**

This parameter is required to enable communication with the web service.
The URL should be in the format `http[s]://host:port/report`.

-   By default, the web service listens on port 10053.
A different port can be specified in the web service [configuration file](/manual/appendix/config/zabbix_web_service).
-   Specifying the `/report` path is mandatory (the path is hardcoded and cannot be changed).

Example:

```default
WebServiceURL=http://localhost:10053/report
```

::: noteimportant
It is strongly recommended to set up encryption between Zabbix server and Zabbix web service [using certificates](/manual/encryption/using_certificates).
By default, data transmitted between Zabbix server and Zabbix web service is not encrypted, which can lead to unauthorized access.
:::

**StartReportWriters**

This parameter determines how many report writer processes should be started.
If it is not set or equals 0, report generation is disabled.
Based on the number and frequency of reports required, it is possible to enable from 1 to 100 report writer processes.

Example:

```default
StartReportWriters=3
```

[comment]: # ({/14af0536-064f3be0})

[comment]: # ({4e825787-613109e8})
##### Zabbix frontend

A *Frontend URL* parameter should be set to enable communication between Zabbix frontend and Zabbix web service:

-   Proceed to the *Administration > General > Other* frontend menu section
-   Specify the full URL of the Zabbix web interface in the *Frontend URL* parameter

![frontend\_url.png](../../../../assets/en/manual/appendix/install/frontend_url.png)

::: notetip
Once the setup procedure is completed, you may want to configure and send a [test report](/manual/config/reports#testing) to make sure everything works correctly.
:::

[comment]: # ({/4e825787-613109e8})
