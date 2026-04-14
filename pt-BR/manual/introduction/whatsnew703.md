[comment]: # ({bdf7d8a8-ebe04d16})
# 8 Novidades do Zabbix 7.0.3

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_703#breaking_changes) para esta versão.

[comment]: # ({/bdf7d8a8-ebe04d16})

[comment]: # ({df7a2c84-b336e0e4})
## Items

[comment]: # ({/df7a2c84-b336e0e4})

[comment]: # ({a4756ffe-b36a6bdf})
#### Descoberta de grupo de proxy

Um **zabbix[proxy group,discovery]** [item interno](/manual/config/items/itemtypes/internal#proxy.group.e) foi adicionado, retornando uma lista de grupos de proxy com dados de configuração e dados em tempo real.

[comment]: # ({/a4756ffe-b36a6bdf})

[comment]: # ({71ce006b-830bbc97})
#### Caracteres especiais suportados na senha do usuário da verificação ODBC

Agora, caracteres especiais são suportados ao especificar a senha do usuário da [verificação ODBC](/manual/config/items/itemtypes/odbc_checks#item-configuration-in-zabbix-frontend) no frontend.

[comment]: # ({/71ce006b-830bbc97})
