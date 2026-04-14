[comment]: # aside:1

[comment]: # ({55c1aa66-184c01b6})
# Objeto de grupo de proxy

Os seguintes objetos estão diretamente relacionados à API `proxygroup`.

[comment]: # ({/55c1aa66-184c01b6})

[comment]: # ({02f9d35f-98298e41})
### Grupo de proxy

O objeto grupo de proxy possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|proxy_groupid|ID|ID do grupo de proxy.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do grupo de proxy.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|description|text|Descrição do grupo de proxy.|
|failover_delay|string|Período durante o qual um proxy no grupo de proxy deve se comunicar com o Zabbix server para ser considerado online.<br><br>Sufixos de tempo são suportados, por exemplo, 30s, 1m.<br>Macros de usuário são suportadas.<br><br>Valores possíveis: 10s-15m.<br><br>Padrão: 1m.|
|min_online|string|Número mínimo de proxies online necessários para manter o grupo de proxy online.<br><br>Macros de usuário são suportadas.<br><br>Faixa de valores possíveis: 1-1000.<br><br>Padrão: 1.|
|state|integer|Estado do grupo de proxy.<br><br>Valores possíveis:<br>0 - Desconhecido;<br>1 - Offline;<br>2 - Recuperando;<br>3 - Online;<br>4 - Degradando.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/02f9d35f-98298e41})
