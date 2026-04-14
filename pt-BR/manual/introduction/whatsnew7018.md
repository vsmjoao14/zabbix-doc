[comment]: # ({1c59dd4d-f6310e68})
# 23 Novidades do Zabbix 7.0.18

[comment]: # ({/1c59dd4d-f6310e68})

[comment]: # ({a4f69523-9f2be1e9})
#### Suporte ao TimescaleDB 2.21

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.21.X.

[comment]: # ({/a4f69523-9f2be1e9})

[comment]: # ({910ed579-snmp})
#### Recarregamento automático das credenciais SNMPv3

As verificações de item SNMP agent walk[] e get[] agora recarregam automaticamente as configurações de autenticação e privacidade SNMPv3 atualizadas quando a interface SNMPv3 correspondente é modificada.
O comando manual de recarregamento de cache [-R snmp_cache_reload](/manual/concepts/server#runtime-control) permanece disponível para solução de problemas e para dispositivos que não estão totalmente em conformidade com as especificações SNMPv3.

[comment]: # ({/910ed579-snmp})

[comment]: # ({64fb046f-b3a77c02})
#### Suporte adicional de função para o plugin Oracle

Os [items](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracle.diskgroups.stats) do plugin Oracle para o Zabbix agent 2 agora suportam funções adicionais, como SysBACKUP, SysDG, SysKM ou SysRAC nas opções de login.

[comment]: # ({/64fb046f-b3a77c02})

[comment]: # ({0b348be5-parameter})
#### smart.disk.discovery — novo parâmetro **type**

O item [smart.disk.discovery](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#smart.disk.discovery) (plugin S.M.A.R.T. do Zabbix agent 2) agora aceita um parâmetro **type** opcional para especificar um valor a ser pesquisado nos discos.

[comment]: # ({/0b348be5-parameter})
