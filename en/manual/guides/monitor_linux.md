[comment]: # ({c1e59960-db070ecb})

# 1 Monitor Linux with Zabbix agent

[comment]: # ({/c1e59960-db070ecb})

[comment]: # ({d1decc72-92985fd3})

## Introduction

This page walks you through the steps required to start basic monitoring of Linux machines with Zabbix. 
The steps described in this tutorial can be applied to any Linux-based operating system. 

[comment]: # ({/d1decc72-92985fd3})

[comment]: # ({4fcfb03d-50d3f021})

**Who this guide is for**

This guide is designed for new Zabbix users and contains the minimum set of steps required to enable basic monitoring of 
your Linux machine. If you are looking for deep customization options or require more advanced configuration, 
see [Configuration](/manual/config) section of Zabbix manual.  

[comment]: # ({/4fcfb03d-50d3f021})

[comment]: # ({4f3b23f0-4c9eae4f})

**Prerequisites**

Before proceeding with this guide, you need to [download and install](https://www.zabbix.com/download) Zabbix server and Zabbix frontend according to the instructions for your OS. 

[comment]: # ({/4f3b23f0-4c9eae4f})

[comment]: # ({b7e398a6-7e39c6ae})

## Install Zabbix agent

Zabbix agent is the process responsible for gathering data. 

Check your Zabbix server version:

    zabbix_server -V

Install Zabbix agent of the same version (recommended) on the Linux machine that you want to monitor. 
Based on your monitoring needs, it may be the same machine, where Zabbix server is installed, or a completely different 
machine. 

Choose the most suitable installation method:

- Run as a Docker container - see the list of available images in 
[Zabbix Docker repository](https://hub.docker.com/r/zabbix/zabbix-agent/).

- Install from Zabbix [packages](https://www.zabbix.com/download) (available for Alma Linux, CentOS, Debian, 
Oracle Linux, Raspberry Pi OS, RHEL, Rocky Linux, SUSE Linux Enterprise Server, Ubuntu). 

- Compile [from sources](/manual/installation/install). 

[comment]: # ({/b7e398a6-7e39c6ae})

[comment]: # ({60dcfcb5-7c299256})

## Configure Zabbix for monitoring

Zabbix agent can collect metrics in active or passive mode (simultaneously). 

::: noteclassic
A passive check is a simple data request. Zabbix server or proxy asks for some data (for example, CPU load) and Zabbix 
agent sends back the result to the server. Active checks require more complex processing. The Agent must first retrieve 
from the server(s) a list of items for independent processing and then bulk send the data back. 
See [Passive and active agent checks](/manual/appendix/items/activepassive) for more info.
:::

Monitoring templates provided by Zabbix usually offer two alternatives - a template for Zabbix agent and a template for 
Zabbix agent (active). With the first option, the Agent will collect metrics in passive mode. 
Such templates will deliver identical monitoring results, but using different communication protocols. 

Further Zabbix configuration depends on whether you select a template for [active](#active-checks) or 
[passive](#passive-checks) Zabbix agent checks.

[comment]: # ({/60dcfcb5-7c299256})

[comment]: # ({5410a86a-05a855b6})

### Passive checks

[comment]: # ({/5410a86a-05a855b6})

[comment]: # ({3dfd4eb0-8c4b8b4b})

#### Zabbix agent

1\. Open the Agent configuration file on the machine where the Agent is installed.

    sudo vi /etc/zabbix/zabbix_agentd.conf

2\. Add the IP address or DNS name of your Zabbix server to the Server parameter.

    Server=192.0.2.22

3\. Restart Zabbix agent.

    systemctl restart zabbix-agent

[comment]: # ({/3dfd4eb0-8c4b8b4b})

[comment]: # ({83e6bf81-eeb16169})

#### Zabbix frontend

1\. Log in to Zabbix frontend.

2\. [Create a host](/manual/config/hosts/host) in Zabbix web interface. 

-   In the *Host name* field, enter a host name (e.g., "Linux server").
-   In the *Templates* field, type or select the template "Linux by Zabbix agent" that will be [linked](/manual/config/templates/linking) to the host.
-   In the *Host groups* field, type or select a host group (e.g., "Linux servers").
-   In the *Interfaces* parameter, add *Agent* interface and specify the IP address or DNS name of the Linux machine where the Agent is installed. 

![](../../../assets/en/manual/guides/linux_host_passive.png){width="600"}

3\. Click on *Add* to add the host. This host will represent the monitored Linux machine.

[comment]: # ({/83e6bf81-eeb16169})

[comment]: # ({4353394a-bccd276a})

### Active checks

[comment]: # ({/4353394a-bccd276a})

[comment]: # ({e11c6455-2174196f})

#### Zabbix agent

1\. Open the Agent configuration file on the machine where the Agent is installed.

    sudo vi /etc/zabbix/zabbix_agentd.conf

2\. Add the IP address or DNS name (and optional port) of your Zabbix server to the ServerActive parameter. For example:

    ServerActive=192.0.2.0:10051

Zabbix agent will use this address to connect to Zabbix server's trapper port (default: 10051) and request the configuration data for active checks.

3\. Define the Hostname parameter, which must match the host name that will be defined in [Zabbix frontend](#zabbix-frontend). In our example, it is:

    Hostname=Linux server

The Hostname value must match because, for active checks, Zabbix agent uses it to retrieve the correct host configuration from the server. Specifically, the Agent initiates a connection to the Server and identifies itself using the Hostname value. The Server then provides the monitoring configuration for that host. If these values differ, the Agent will not receive the appropriate configuration, resulting in missing metrics or monitoring issues.

4\. Restart Zabbix agent.

    systemctl restart zabbix-agent

[comment]: # ({/e11c6455-2174196f})

[comment]: # ({f1e8e914-0ad06d68})

#### Zabbix frontend

1\. Log in to Zabbix frontend.

2\. [Create a host](/manual/config/hosts/host) in Zabbix web interface. 

-   In the *Host name* field, enter a host name (e.g., "Linux server")  that matches the *Hostname* parameter value defined earlier in the Agent configuration file.
-   In the *Templates* field, type or select the template "Linux by Zabbix agent active" that will be [linked](/manual/config/templates/linking) to the host.
-   In the *Host groups* field, type or select a host group (e.g., "Linux servers").
-   Leave *Interfaces* undefined; an interface is not necessary for active checks because the Agent initiates the connection to the server instead of listening for a connection from the server.

![](../../../assets/en/manual/guides/linux_host_active.png){width="600"}

3\. Click on *Add* to add the host. This host will represent the monitored Linux machine.

[comment]: # ({/f1e8e914-0ad06d68})

[comment]: # ({fb812775-3f93d055})

## View collected metrics

Congratulations! At this point, Zabbix is already monitoring your Linux machine. 

To view collected metrics, open the *Monitoring->Hosts* 
[menu section](/manual/web_interface/frontend_sections/monitoring/hosts) and click on the *Latest data* next to the host. 

![](../../../assets/en/manual/guides/linux_latest_data.png){width="600"}

This action will open a list of all the latest metrics collected from Linux server host.

![](../../../assets/en/manual/guides/linux_latest_data1.png){width="600"}

[comment]: # ({/fb812775-3f93d055})

[comment]: # ({86f39343-642d128d})

## Set up problem alerts

Zabbix can notify you about a problem with your infrastructure using a variety of methods. 
This guide provides configuration steps for sending email alerts. 

1\. Go to the *User settings -> Profile*, switch to the tab *Media* and 
[add your email](/manual/quickstart/login#adding-user).

![](../../../assets/en/manual/quickstart/new_media.png){width="600"}

2\. Follow the guide for [Receiving problem notification](/manual/quickstart/notification).

Next time, when Zabbix detects a problem you should receive an alert via email.

[comment]: # ({/86f39343-642d128d})

[comment]: # ({f9994e8b-655dbd9e})

## Test your configuration

On Linux, you can simulate high CPU load and as a result receive a problem alert by running:

    cat /dev/urandom | md5sum

You may need to run several [md5sum](https://en.wikipedia.org/wiki/Md5sum) processes for CPU load to exceed the threshold.

When Zabbix detects the problem, it will appear in the Monitoring->Problems section.

![](../../../assets/en/manual/guides/linux_problem.png){width="600"}

If the alerts are [configured](#set-up-problem-alerts), you will also receive the problem notification. 

[comment]: # ({/f9994e8b-655dbd9e})

[comment]: # ({6050eff3-f1a71ba4})

**See also:**

- [Creating an item](/manual/config/items/item) - 
how to start monitoring additional metrics (custom monitoring without templates).
- [Zabbix agent items](/manual/config/items/itemtypes/zabbix_agent), 
[Zabbix agent items for Windows](/manual/config/items/itemtypes/zabbix_agent/win_keys) - 
full list of metrics you can monitor using Zabbix agent on Windows.
- [Problem escalations](/manual/config/notifications/action/escalations) - how to create multi-step alert scenarios 
(e.g., first send message to the system administrator, then, if a problem is not resolved in 45 minutes, 
send message to the data center manager).
- [Installation from packages](/manual/installation/install_from_packages) - how to install Zabbix components using official RPM and DEB packages for various Linux distributions, ensuring access to the latest features and bug fixes.

[comment]: # ({/6050eff3-f1a71ba4})
