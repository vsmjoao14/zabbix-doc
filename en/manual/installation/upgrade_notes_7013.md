[comment]: # ({797dcb36-e03ef403})
# 24 Upgrade notes for 7.0.13

[comment]: # ({/797dcb36-e03ef403})

[comment]: # ({e351bcdd-fdf1e4ea})
#### Secret macro resolution

[Secret user macro](/manual/config/macros/secret_macros) values will now remain masked in [locations](/manual/config/macros/secret_macros#unmasked-locations) that support secret macro resolution if they are referenced indirectly.
For example, {ITEM.KEY}, {ITEM.KEY<1-9>}, {LLDRULE.KEY} built-in macros used in media types (Script or Webhook parameters) will resolve to item keys containing masked secret macros, such as `net.tcp.port[******,******]` instead of `net.tcp.port[192.0.2.0,80]`.

[comment]: # ({/e351bcdd-fdf1e4ea})

[comment]: # ({b83ccf6d-e6a5ac09})
#### Interface availability calculation

Host interface availability overall status calculation is now only affected by Zabbix agent, IPMI agent, JMX agent, or SNMP agent items. Other item types using interface like simple checks can't change the interface status so they are now excluded from the overall status calculation.

[comment]: # ({/b83ccf6d-e6a5ac09})
