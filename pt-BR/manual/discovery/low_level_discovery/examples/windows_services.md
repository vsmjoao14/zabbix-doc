[comment]: # ({a4d380ae-b42a3fab})
# 9 Descoberta de serviços do Windows

[comment]: # ({/a4d380ae-b42a3fab})

[comment]: # ({b48a59b0-b48a59b0})
#### Visão geral

De maneira semelhante ao [arquivo
sistemas](/manual/discovery/low_level_discovery#configuring_low-level_discovery)
são descobertos, é possível descobrir também os serviços do Windows.

[comment]: # ({/b48a59b0-b48a59b0})

[comment]: # ({e0814dcd-ba2093da})
#### Chave do item

O item a ser usado na [regra de descoberta](/manual/discovery/low_level_discovery#discovery_rule) é

    service.discovery

[comment]: # ({/e0814dcd-ba2093da})

[comment]: # ({a834ccab-058eb654})
#### Macros suportadas

As seguintes macros são suportadas para uso na
[regra de descoberta](/manual/discovery/low_level_discovery#filter)
(filtro) e nos protótipos de items, triggers e gráficos:

|Macro|Descrição|
|-----|---------|
|{\#SERVICE.NAME}|Nome do serviço.|
|{\#SERVICE.DISPLAYNAME}|Nome do serviço exibido.|
|{\#SERVICE.DESCRIPTION}|Descrição do serviço.|
|{\#SERVICE.STATE}|Valor numérico do estado do serviço.<br>Veja o item [service.info](/manual/config/items/itemtypes/zabbix_agent/win_keys#service-info) para detalhes.|
|{\#SERVICE.STATENAME}|Nome do estado do serviço.<br>Veja o item [service.info](/manual/config/items/itemtypes/zabbix_agent/win_keys#service-info) para detalhes.|
|{\#SERVICE.PATH}|Caminho do serviço.|
|{\#SERVICE.USER}|Usuário do serviço.|
|{\#SERVICE.STARTUP}|Valor numérico do tipo de inicialização do serviço.<br>Veja o item [service.info](/manual/config/items/itemtypes/zabbix_agent/win_keys#service-info) para detalhes.|
|{\#SERVICE.STARTUPNAME}|Nome do tipo de inicialização do serviço.<br>Veja o item [service.info](/manual/config/items/itemtypes/zabbix_agent/win_keys#service-info) para detalhes.|
|{\#SERVICE.STARTUPTRIGGER}|Valor numérico para indicar se o tipo de inicialização do serviço possui:<br>0 - sem triggers de inicialização<br>1 - possui triggers de inicialização<br>É útil para descobrir tipos de inicialização de serviço como *Automático (início por trigger)*, *Automático atrasado (início por trigger)* e *Manual (início por trigger).*<br>|

Com base na descoberta de serviços do Windows, você pode criar um
protótipo de [item](/manual/config/items/itemtypes/zabbix_agent/win_keys)
como

    service.info[{#SERVICE.NAME},<param>]

onde `param` aceita os seguintes valores: *state*, *displayname*,
*path*, *user*, *startup* ou *description*.

Por exemplo, para obter o nome exibido de um serviço, você pode usar um
item "service.info\[{\#SERVICE.NAME},displayname\]". Se o valor de `param`
não for especificado ("service.info\[{\#SERVICE.NAME}\]"), o parâmetro padrão
*state* será usado.

[comment]: # ({/a834ccab-058eb654})
