[comment]: # ({8fc97588-8fc97588})
# 5 Frontend maintenance mode

[comment]: # ({/8fc97588-8fc97588})

[comment]: # ({46514efb-fca7c17f})
#### Overview

It is possible to temporarily disable Zabbix frontend to restrict access. This is useful for protecting Zabbix database from user-initiated changes, preserving its integrity.

While Zabbix frontend is in maintenance mode, you can safely stop the database and perform maintenance tasks.

Users from defined IP addresses will be able to interact with the frontend normally during maintenance mode.


[comment]: # ({/46514efb-fca7c17f})

[comment]: # ({6a118718-dcfd8b13})
#### Configuration

To enable maintenance mode, open the `maintenance.inc.php` file (located in `/conf` of the Zabbix HTML document directory 
on the web server) and uncomment the following lines:

    // Maintenance mode.
    define('ZBX_DENY_GUI_ACCESS', 1);

    // Array of IP addresses, which are allowed to connect to frontend (optional).
    $ZBX_GUI_ACCESS_IP_RANGE = array('127.0.0.1');

    // Message shown on warning screen (optional).
    $ZBX_GUI_ACCESS_MESSAGE = 'We are upgrading MySQL database till 15:00. Stay tuned...';

[comment]: # ({/6a118718-dcfd8b13})

[comment]: # ({728cf2a7-ae331777})

::: notetip
In most cases, the `maintenance.inc.php` file is located in `/conf` of the Zabbix HTML document directory on the web server. 
However, some operating systems and web servers may use a different location.

For example, the location for:

-  SUSE and RedHat is `/etc/zabbix/web/maintenance.inc.php`.
-  Debian-based systems is `/usr/share/zabbix/conf/`.

See also [Copying PHP files](/manual/installation/install#copying-php-files). 
:::

| Parameter | Details |
|--|--------|
| **ZBX\_DENY\_GUI\_ACCESS** | If defined with any value, maintenance mode will be enabled. <br>To disable maintenance mode, comment out or delete. |
| **ZBX\_GUI\_ACCESS\_IP\_RANGE** | Array of IP addresses, which are allowed to connect to the frontend (optional).<br>For example:<br>`array('192.168.1.1', '192.168.1.2')` |
| **ZBX\_GUI\_ACCESS\_MESSAGE** | A message to inform users about the maintenance (optional). <br>If undefined, the default message *'Zabbix is under maintenance'* will be used. |

[comment]: # ({/728cf2a7-ae331777})

[comment]: # ({ca8463c2-987fdc44})
#### Display

Users will see the following screen when trying to access Zabbix frontend while in maintenance mode. The screen is 
refreshed every 30 seconds in order to return to a normal state without user intervention when the maintenance is over.

![](../../../assets/en/manual/web_interface/frontend_maintenance.png)

IP addresses defined in *ZBX\_GUI\_ACCESS\_IP\_RANGE* will be able to access the frontend as usual.

[comment]: # ({/ca8463c2-987fdc44})
