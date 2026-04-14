[comment]: # ({1825d7ea-ec525f2f})
# 8 Descoberta de serviços systemd

[comment]: # ({/1825d7ea-ec525f2f})

[comment]: # ({f72274ad-6e5dadb8})
#### Visão geral

É possível [descobrir](/manual/discovery/low_level_discovery)
unidades systemd (serviços, por padrão) com Zabbix.

[comment]: # ({/f72274ad-6e5dadb8})

[comment]: # ({1f2028b1-e655c9cf})
#### Chave do item

O item a ser usado na [descoberta
regra](/manual/discovery/low_level_discovery#discovery_rule) é a

    systemd.unit.discovery

::: não importante
este
[item](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2) é
suportado apenas no agente Zabbix 2.
:::

Este item retorna um JSON com informações sobre unidades systemd, por
exemplo:

    [{
        "{#UNIT.NAME}": "mysqld.service",
        "{#UNIT.DESCRIPTION}": "Servidor MySQL",
        "{#UNIT.LOADSTATE}": "carregado",
        "{#UNIT.ACTIVESTATE}": "ativo",
        "{#UNIT.SUBSTATE}": "executando",
        "{#UNIT.FOLLOWED}": "",
        "{#UNIT.PATH}": "/org/freedesktop/systemd1/unit/mysqld_2eservice",
        "{#UNIT.JOBID}": 0,
        "{#UNIT.JOBTYPE}": ""
        "{#UNIT.JOBPATH}": "/",
        "{#UNIT.UNITFILESTATE}": "habilitado"
    }, {
        "{#UNIT.NAME}": "systemd-journald.socket",
        "{#UNIT.DESCRIPTION}": "Soquete de diário",
        "{#UNIT.LOADSTATE}": "carregado",
        "{#UNIT.ACTIVESTATE}": "ativo",
        "{#UNIT.SUBSTATE}": "executando",
        "{#UNIT.FOLLOWED}": "",
        "{#UNIT.PATH}": "/org/freedesktop/systemd1/unit/systemd_2djournald_2esocket",
        "{#UNIT.JOBID}": 0,
        "{#UNIT.JOBTYPE}": "",
        "{#UNIT.JOBPATH}": "/"
        "{#UNIT.UNITFILESTATE}": "habilitado"
    }]

[comment]: # ({/1f2028b1-e655c9cf})

[comment]: # ({cbc19e2b-2d3b32d7})
##### Descoberta de unidades systemd desabilitadas

Também é possível descobrir unidades systemd **desabilitadas**. Neste caso,
três macros são retornadas no JSON resultante:

-    {#UNIT.PATH}
-    {#UNIT.ACTIVESTATE}
-    {#UNIT.UNITFILESTATE}.

::: noteimportant
Para que items e triggers sejam criados a partir de protótipos para unidades systemd desabilitadas, certifique-se de
ajustar (ou remover) os filtros LLD proibitivos para {#UNIT.ACTIVESTATE} e {#UNIT.UNITFILESTATE}.
:::

[comment]: # ({/cbc19e2b-2d3b32d7})

[comment]: # ({85c44d09-0272b801})
#### Macros compatíveis

As seguintes macros têm suporte para uso na regra de descoberta
[filtro](/manual/discovery/low_level_discovery#discovery_rule_filter)
e protótipos de itens, gatilhos e gráficos:

|Macro|Descrição|
|-----|-----------|
|{\#UNIT.NAME}|Nome da unidade primária.|
|{\#UNIT.DESCRIPTION}|Descrição legível por humanos.|
|{\#UNIT.LOADSTATE}|Estado de carregamento (ou seja, se o arquivo de unidade foi carregado com sucesso)|
|{\#UNIT.ACTIVESTATE}|Estado ativo (ou seja, se a unidade está iniciada ou não)|
|{\#UNIT.SUBSTATE}|Subestado (uma versão mais refinada do estado ativo que é específico para o tipo de unidade, que o estado ativo não é)|
|{\#UNIT.FOLLOWED}|Unidade que está sendo seguida em seu estado por esta unidade, se houver; caso contrário, uma string vazia.|
|{\#UNIT.PATH}|Caminho do objeto da unidade.|
|{\#UNIT.JOBID}|ID de trabalho numérico se houver um trabalho na fila para a unidade de trabalho; 0 caso contrário.|
|{\#UNIT.JOBTYPE}|Tipo de trabalho.|
|{\#UNIT.JOBPATH}|Caminho do objeto de trabalho.|
|{\#UNIT.UNITFILESTATE}|O estado de instalação do arquivo de unidade.|

[comment]: # ({/85c44d09-0272b801})

[comment]: # ({93b3d9f5-c8363d40})
### Protótipos de item

Protótipos de item que podem ser criados com base na descoberta de serviços systemd
incluem, por exemplo:

-   Nome do item: `{#UNIT.DESCRIPTION} active state info`; chave do item:
    `systemd.unit.info["{#UNIT.NAME}"]`
-   Nome do item: `{#UNIT.DESCRIPTION} load state info`; chave do item:
    `systemd.unit.info["{#UNIT.NAME}",LoadState]`

[comment]: # ({/93b3d9f5-c8363d40})
