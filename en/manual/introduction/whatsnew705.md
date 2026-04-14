[comment]: # ({99001c2a-59713b54})
# 10 What's new in Zabbix 7.0.5

See [breaking changes](/manual/installation/upgrade_notes_705#breaking_changes) for this version.

[comment]: # ({/99001c2a-59713b54})

[comment]: # ({9f40da6e-3a9275b7})
#### Internal item for monitoring high-availability manager

The `ha manager` (high-availability manager) process now can be monitored by the zabbix[process*] [internal item](/manual/config/items/itemtypes/internal#process).

[comment]: # ({/9f40da6e-3a9275b7})

[comment]: # ({91535810-5e86b129})

#### HashiCorp token auto renewal

For HashiCorp [vault secrets](/manual/config/secrets/hashicorp), the automatic renewal of service tokens and periodic 
service tokens is now supported. If Zabbix detects that a token is renewable, it will keep automatically renewing it until 
the token's maximum TTL is reached or, in the case of periodic service tokens, indefinitely.

[comment]: # ({/91535810-5e86b129})

[comment]: # ({2d68dc89-775086b2})

#### Binary item selection for export

Binary item selection is now supported when configuring a [connector](/manual/config/export/streaming#configuration).

[comment]: # ({/2d68dc89-775086b2})

[comment]: # ({01150692-6c448325})
#### Templates

For new templates and changes to existing templates, see [Template changes](/manual/installation/template_changes#changes-in-7.0.5).

[comment]: # ({/01150692-6c448325})
