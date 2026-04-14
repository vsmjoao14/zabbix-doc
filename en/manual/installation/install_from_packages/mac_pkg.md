[comment]: # ({17a855d5-bfa3f768})
# 2 macOS agent installation from PKG

[comment]: # ({/17a855d5-bfa3f768})

[comment]: # ({21f34336-5eec6c30})
#### Overview

Zabbix agent can be installed on macOS using PKG installer packages, available for [download](https://www.zabbix.com/download_agents?os=macOS).

Zabbix agent packages are available with or without [encryption](/manual/encryption).

[comment]: # ({/21f34336-5eec6c30})

[comment]: # ({afc209f0-3688af62})
#### Installing agent

The agent can be installed using the graphical user interface or from the command line, for example:

```bash
sudo installer -pkg zabbix_agent-7.0.0-macos-arm64-openssl.pkg -target /
```

Make sure to use the correct Zabbix package version in the command.
It must match the name of the downloaded package.

[comment]: # ({/afc209f0-3688af62})

[comment]: # ({4c36c45b-052e551c})
#### Running agent

The agent will start automatically after installation or restart.

You may edit the configuration file at `/usr/local/etc/zabbix/zabbix_agentd.conf` if necessary.

To start the agent manually, you may run:

```bash
sudo launchctl start com.zabbix.zabbix_agentd
```

To stop the agent manually:

```bash
sudo launchctl stop com.zabbix.zabbix_agentd
```

During upgrade, the existing configuration file is not overwritten.
Instead a new `zabbix_agentd.conf.NEW` file is created to be used for reviewing and updating the existing configuration file, if necessary.
Remember to restart the agent after manual changes to the configuration file.

[comment]: # ({/4c36c45b-052e551c})

[comment]: # ({8f3bd62c-3150eaf4})
#### Troubleshooting and removing agent

This section lists some useful commands that can be used for troubleshooting and removing Zabbix agent installation.

See if Zabbix agent is running:

```bash
ps aux | grep zabbix_agentd
```

See if Zabbix agent has been installed from packages:

```bash
pkgutil --pkgs | grep zabbix 
com.zabbix.pkg.ZabbixAgent
```

See the files that were installed from the installer package (note that the initial `/` is not displayed in this view):

```bash
pkgutil --only-files --files com.zabbix.pkg.ZabbixAgent
Library/LaunchDaemons/com.zabbix.zabbix_agentd.plist                                                                                                                                                                                                                           
usr/local/bin/zabbix_get                                                                                                                                                                                                                                                       
usr/local/bin/zabbix_sender                                                                                                                                                                                                                                                    
usr/local/etc/zabbix/zabbix_agentd/userparameter_examples.conf.NEW                                                                                                                                                                                                             
usr/local/etc/zabbix/zabbix_agentd/userparameter_mysql.conf.NEW                                                                                                                                                                                                                
usr/local/etc/zabbix/zabbix_agentd.conf.NEW                                                                                                                                                                                                                                    
usr/local/sbin/zabbix_agentd
```

Stop Zabbix agent if it was launched with `launchctl`:

```bash
sudo launchctl unload /Library/LaunchDaemons/com.zabbix.zabbix_agentd.plist
```

Remove files (including configuration and logs) that were installed with installer package:

```bash
sudo rm -f /Library/LaunchDaemons/com.zabbix.zabbix_agentd.plist
sudo rm -f /usr/local/sbin/zabbix_agentd
sudo rm -f /usr/local/bin/zabbix_get
sudo rm -f /usr/local/bin/zabbix_sender
sudo rm -rf /usr/local/etc/zabbix
sudo rm -rf /var/log/zabbix
```

Forget that Zabbix agent has been installed:

```bash
sudo pkgutil --forget com.zabbix.pkg.ZabbixAgent
```

[comment]: # ({/8f3bd62c-3150eaf4})
