[comment]: # ({48389315-heading})
# 6 Monitor network traffic with Zabbix

[comment]: # ({/48389315-heading})

[comment]: # ({65284d7b-intro})
### Introduction

This page walks you through the steps required to start basic monitoring of your network traffic with Zabbix. 

[comment]: # ({/65284d7b-intro})

[comment]: # ({2e768c47-purpose})
**Who this guide is for**

This guide is designed for new Zabbix users and contains the minimum set of steps required to enable basic monitoring of 
your network traffic. If you are looking for deep customization options or require more advanced configuration, 
see the [Configuration](/manual/config) section of Zabbix manual.  

[comment]: # ({/2e768c47-purpose})

[comment]: # ({59f10947-require})
**Prerequisites**

Before proceeding with this guide, you need to [download and install](https://www.zabbix.com/download) Zabbix 
server, Zabbix frontend and Zabbix agent according to the instructions for your OS. 
Note that you should install Zabbix agent on the machine that requires traffic monitoring.
This can be either the same host where Zabbix server is installed or a different host.

This guide will provide the instructions on configuring the network traffic monitoring of *eth0* interface
on a separate machine named *Remote host*.

[comment]: # ({/59f10947-require})

[comment]: # ({f8ece309-configure})
### Configure Zabbix for monitoring

Zabbix agent can collect metrics in active or passive mode (simultaneously).
See [Passive and active agent checks](/manual/appendix/items/activepassive) for more info.
In this guide, monitoring by means of passive checks will be described.

[comment]: # ({/f8ece309-configure})

[comment]: # ({3ffcf901-agent})
##### Configuring Zabbix agent

1\. Open the agent configuration file on the machine where the agent is installed (by default, the path is */usr/local/etc/zabbix_agentd.conf*):
 
    sudo vi /usr/local/etc/zabbix_agentd.conf

2\. Add the IP address or DNS name of your Zabbix server to the *Server* parameter. For example:

    Server=192.0.2.22

3\. Restart Zabbix agent:

    systemctl restart zabbix-agent

[comment]: # ({/3ffcf901-agent})

[comment]: # ({24c96093-frontend})
##### Zabbix frontend

1\. Log into Zabbix frontend.

2\. [Create a host](/manual/config/hosts/host) in Zabbix web interface, specifying the IP address or DNS name
of the machine on which the agent is installed.

![](../../../assets/en/manual/guides/traffic_host.png){width="600"}

[comment]: # ({/24c96093-frontend})

[comment]: # ({9831660c-item})
### Create items

Follow the instructions on [creating an item](/manual/config/items/item) to add the items for traffic monitoring, namely:

-   [Incoming traffic](/manual/config/items/itemtypes/zabbix_agent#net.if.in)
-   [Outgoing traffic](/manual/config/items/itemtypes/zabbix_agent#net.if.out)
-   [Total traffic](/manual/config/items/itemtypes/zabbix_agent#net.if.total)

A simple setup for the incoming traffic monitoring item would look as follows:

![](../../../assets/en/manual/guides/traffic_item.png){width="600"}

To make the collected data suitable for practical use, you can set some [preprocessing](/manual/config/items/preprocessing)
steps when creating the items. In the given case, those can be multiplication by 8 (to convert bytes to bits)
and presentation as change per second.

![](../../../assets/en/manual/guides/traffic_item_prepr.png){width="600"}

[comment]: # ({/9831660c-item})

[comment]: # ({1ea8f44e-data})
### View collected data

Congratulations! At this point, Zabbix is already monitoring your network traffic. 

To view collected metrics, open the [*Monitoring → Hosts*](/manual/web_interface/frontend_sections/monitoring/hosts)
menu section and click on the *Latest data* in the row of the host.

![](../../../assets/en/manual/guides/traffic_latest.png){width="600"}

You will see the traffic data.

![](../../../assets/en/manual/guides/traffic_graph.png){width="600"}

[comment]: # ({/1ea8f44e-data})

[comment]: # ({69a95af7-graph})
### View graphs

The data collected can be displayed as [graphs](/manual/web_interface/frontend_sections/monitoring/hosts/graphs).
To view those, in the *Latest data* section click on *Graph* in the row of the item
or select required items and click on *Display graph* below.

![](../../../assets/en/manual/guides/traffic_graph2.png){width="600"}

[comment]: # ({/69a95af7-graph})

[comment]: # ({8fa0173e-trigger})
### Configure triggers

You can set [triggers](/manual/config/triggers) to detect abnormal network traffic. See the instructions on
[configuring a trigger](/manual/config/triggers/trigger) and add the trigger signalling that
the total traffic is too high, for example:

![](../../../assets/en/manual/guides/traffic_trigger.png){width="600"}

Now make the traffic exceed the threshold you have set in the trigger expression
and navigate to the *Monitoring → Problems* to check that the problem is listed there.

![](../../../assets/en/manual/guides/traffic_problem.png){width="600"}

[comment]: # ({/8fa0173e-trigger})

[comment]: # ({8a627649-problem})
### Set up problem alerts

There are several ways of getting notifications about the problem.
Email being the most popular one, follow the instructions on setting up a
[problem notification](/manual/quickstart/notification) via email.
You can also choose other [media types](/manual/config/notifications/media) to be used
for the notification delivery.

[comment]: # ({/8a627649-problem})

[comment]: # ({1f0933d7-further})
**See also:**

- [Problem escalations](/manual/config/notifications/action/escalations) - how to create multi-step alert scenarios 
(e.g., first send message to the system administrator, then, if a problem is not resolved in 45 minutes, 
send message to the data center manager).
- [Problem acknowledgment](/manual/acknowledgment) - how to indicate that the problem is known,
make comments on resolving it, suppress or close the problem.
- [Monitor Linux with Zabbix agent](/manual/guides/monitor_linux) - how to start basic monitoring
of the most important items by linking a pre-configured template.

[comment]: # ({/1f0933d7-further})
