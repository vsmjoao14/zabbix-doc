[comment]: # aside: 1

[comment]: # ({b621845f-bf586210})
# Objeto de nó de alta disponibilidade

O objeto a seguir está relacionado à operação de um cluster de alta disponibilidade
de servidores Zabbix.

[comment]: # ({/b621845f-bf586210})

[comment]: # ({21e2b162-9cc6b816})
### Nó de alta disponibilidade

::: noteclassic
Os nós são criados pelo Zabbix server e não podem ser
modificados via API.
:::

O objeto Nó de alta disponibilidade possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|ha\_nodeid|ID|ID do nó.|
|name|string|Nome atribuído ao nó, usando a entrada de configuração HANodeName do zabbix\_server.conf. Vazio para um server executando em modo standalone.|
|address|string|IP ou nome DNS de onde o nó se conecta.|
|port|integer|Porta na qual o nó está em execução.|
|lastaccess|integer|Tempo de heartbeat, ou seja, tempo da última atualização do nó. Timestamp UTC.|
|status|integer|Estado do nó.<br><br>Valores possíveis:<br>0 - standby;<br>1 - parado manualmente;<br>2 - indisponível;<br>3 - ativo.|

[comment]: # ({/21e2b162-9cc6b816})
