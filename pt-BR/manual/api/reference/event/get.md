[comment]: # ({9464a98f-9464a98f})
## event.get

[comment]: # ({/9464a98f-9464a98f})

[comment]: # ({5c3d7ad5-a2311b6e})
### Descrição

`integer/array event.get(object parameters)`

O método permite recuperar eventos de acordo com os parâmetros fornecidos.

::: noteimportant
Este método pode retornar eventos de uma entidade excluída se esses eventos ainda não tiverem sido removidos pelo housekeeper.
:::

::: noteclassic
Este método está disponível para usuários de qualquer tipo.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/5c3d7ad5-a2311b6e})

[comment]: # ({574b3eb0-99511e47})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|eventids|ID/array|Retorna apenas eventos com os IDs fornecidos.|
|groupids|ID/array|Retorna apenas eventos criados por objetos que pertencem aos grupos de hosts fornecidos.|
|hostids|ID/array|Retorna apenas eventos criados por objetos que pertencem aos hosts fornecidos.|
|objectids|ID/array|Retorna apenas eventos criados pelos objetos fornecidos.|
|source|integer|Retorna apenas eventos com o tipo fornecido.<br><br>Consulte a [página do objeto event](object#event) para uma lista dos tipos de eventos suportados.<br><br>Padrão: 0 - eventos de trigger.|
|object|integer|Retorna apenas eventos criados por objetos do tipo fornecido.<br><br>Consulte a [página do objeto event](object#event) para uma lista dos tipos de objetos suportados.<br><br>Padrão: 0 - trigger.|
|acknowledged|boolean|Se definido como `true`, retorna apenas eventos reconhecidos.|
|action|integer|Retorna apenas eventos para os quais as [ações de atualização de evento](/manual/api/reference/event/acknowledge#parameters) fornecidas foram realizadas. Para várias ações, use uma soma de quaisquer valores de bitmap aceitáveis como máscara de bits (por exemplo, 34 para reconhecer e suprimir evento).|
|action_userids|ID/array|Retorna apenas eventos com os IDs dos usuários que realizaram as ações de atualização de evento.|
|suppressed|boolean|Se definido como `true`, retorna apenas eventos suprimidos.|
|symptom|boolean|Se definido como `true`, retorna apenas eventos de sintoma.|
|severities|integer/array|Retorna apenas eventos com as gravidades fornecidas. Aplica-se apenas se o objeto for trigger.|
|trigger_severities|integer/array|Retorna apenas eventos com as gravidades de trigger fornecidas. Aplica-se apenas se o objeto for trigger.|
|evaltype|integer|[Método de avaliação](/manual/web_interface/frontend_sections/monitoring/problems#using-filter) de tag.<br><br>Valores possíveis:<br>0 - *(padrão)* E/Ou;<br>2 - Ou.|
|tags|array|Retorna apenas eventos com as tags fornecidas.<br>Formato: `[{"tag": "<tag>", "value": "<value>", "operator": "<operator>"}, ...]`.<br>Um array vazio retorna todos os eventos.<br><br>Valores possíveis para [operator](/manual/web_interface/frontend_sections/monitoring/problems#using-filter):<br>0 - *(padrão)* Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Não é igual;<br>4 - Existe;<br>5 - Não existe.|
|eventid\_from|string|Retorna apenas eventos com IDs maiores ou iguais ao ID fornecido.|
|eventid\_till|string|Retorna apenas eventos com IDs menores ou iguais ao ID fornecido.|
|time\_from|timestamp|Retorna apenas eventos criados no ou após o horário fornecido.|
|time\_till|timestamp|Retorna apenas eventos criados no ou antes do horário fornecido.|
|problem\_time\_from|timestamp|Retorna apenas eventos que estavam no estado de problema a partir de `problem_time_from`, independentemente de seu status atual. Aplica-se apenas quando a origem é um evento de trigger e o objeto é um trigger. Este parâmetro é obrigatório se `problem_time_till` for especificado.|
|problem\_time\_till|timestamp|Retorna apenas eventos que estavam no estado de problema até `problem_time_till`, independentemente de seu status atual. Aplica-se apenas quando a origem é um evento de trigger e o objeto é um trigger. Este parâmetro é obrigatório se `problem_time_from` for especificado.|
|value|integer/array|Retorna apenas eventos com os valores fornecidos.|
|selectAcknowledges|query|Retorna uma propriedade `acknowledges` com as atualizações do evento. As atualizações de evento são classificadas em ordem cronológica inversa.<br><br>O objeto de atualização de evento possui as seguintes propriedades:<br>`acknowledgeid` - `(ID)` ID do reconhecimento;<br>`userid` - `(ID)` ID do usuário que atualizou o evento;<br>`clock` - `(timestamp)` horário em que o evento foi atualizado;<br>`message` - `(string)` texto da mensagem;<br>`action` - `(integer)` ação de atualização que foi realizada, consulte [`event.acknowledge`](/manual/api/reference/event/acknowledge);<br>`old_severity` - `(integer)` gravidade do evento antes desta ação de atualização;<br>`new_severity` - `(integer)` gravidade do evento após esta ação de atualização;<br>`suppress_until` - `(timestamp)` horário até o qual o evento será suprimido;<br>`taskid` - `(ID)` ID da tarefa se o evento atual estiver passando por uma alteração de classificação;<br>`username` - `(string)` nome de usuário do usuário que atualizou o evento;<br>`name` - `(string)` nome do usuário que atualizou o evento;<br>`surname` - `(string)` sobrenome do usuário que atualizou o evento.<br><br>Suporta `count`.|
|selectAlerts|query|Retorna uma propriedade [`alerts`](/manual/api/reference/alert/object) com os alertas gerados pelo evento. Os alertas são classificados em ordem cronológica inversa.|
|selectHosts|query|Retorna uma propriedade [`hosts`](/manual/api/reference/host/object) com os hosts que contêm o objeto que criou o evento. Suportado apenas para eventos gerados por triggers, items ou regras LLD.|
|selectRelatedObject|query|Retorna uma propriedade `relatedObject` com o objeto que criou o evento. O tipo de objeto retornado depende do tipo de evento.|
|selectSuppressionData|query|Retorna uma propriedade `suppression_data` com a lista de manutenções ativas e supressões manuais:<br>`maintenanceid` - `(ID)` ID da manutenção;<br>`userid` - `(ID)` ID do usuário que suprimiu o evento;<br>`suppress_until` - `(integer)` horário até o qual o evento será suprimido.|
|selectTags|query|Retorna uma propriedade [`tags`](/manual/api/reference/event/object#event-tag) com as tags do evento.|
|filter|object|Retorna apenas os resultados que correspondem exatamente ao filtro fornecido.<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são um único valor ou um array de valores para comparar.<br><br>Não suporta propriedades do tipo de dado `text` [data type](/manual/api/reference_commentary#data-types).|
|sortfield|string/array|Classifica o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `eventid`, `objectid`, `clock`.<br><br>Valores possíveis quando usado junto com `groupBy`: `objectid`.<br><br>Valores possíveis quando usado junto com `countOutput` e `groupBy`: `objectid`, `rowscount`.|
|groupBy|string/array|Agrupa os resultados pelas propriedades fornecidas. As propriedades especificadas serão retornadas nos resultados.<br><br>Valores possíveis: `objectid`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|
|select\_acknowledges<br>(obsoleto)|query|Este parâmetro está obsoleto, use `selectAcknowledges` em seu lugar.<br>Retorna uma propriedade `acknowledges` com as atualizações do evento.<br>As atualizações de evento são classificadas em ordem cronológica inversa.<br><br>O objeto de atualização de evento possui as seguintes propriedades:<br>`acknowledgeid` - `(ID)` ID do reconhecimento;<br>`userid` - `(ID)` ID do usuário que atualizou o evento;<br>`clock` - `(timestamp)` horário em que o evento foi atualizado;<br>`message` - `(string)` texto da mensagem;<br>`action` - `(integer)` ação de atualização que foi realizada, consulte [`event.acknowledge`](/manual/api/reference/event/acknowledge);<br>`old_severity` - `(integer)` gravidade do evento antes desta ação de atualização;<br>`new_severity` - `(integer)` gravidade do evento após esta ação de atualização;<br>`suppress_until` - `(timestamp)` horário até o qual o evento será suprimido;<br>`taskid` - `(ID)` ID da tarefa se o evento atual estiver passando por uma alteração de classificação;<br>`username` - `(string)` nome de usuário do usuário que atualizou o evento;<br>`name` - `(string)` nome do usuário que atualizou o evento;<br>`surname` - `(string)` sobrenome do usuário que atualizou o evento.<br><br>Suporta `count`.|
|select\_alerts<br>(obsoleto)|query|Este parâmetro está obsoleto, use `selectAlerts` em seu lugar.<br>Retorna uma propriedade [`alerts`](/manual/api/reference/alert/object) com os alertas gerados pelo evento.<br>Os alertas são classificados em ordem cronológica inversa.|

[comment]: # ({/574b3eb0-99511e47})

[comment]: # ({e9f1f4d9-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- um array de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` foi usado, mas o parâmetro `groupBy` não foi usado;
- um array de objetos com resultados de agregação, se o parâmetro `groupBy` foi usado.

[comment]: # ({/e9f1f4d9-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({70ce5d87-7bd1e923})
#### Recuperando eventos de trigger

Recupere os eventos mais recentes do trigger "22395".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "event.get",
    "params": {
        "output": "extend",
        "selectAcknowledges": "extend",
        "selectSuppressionData": "extend",
        "selectTags": "extend",
        "objectids": "22395",
        "sortfield": ["clock", "eventid"],
        "sortorder": "DESC"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "eventid": "20",
            "source": "0",
            "object": "0",
            "objectid": "22395",
            "clock": "1728658089",
            "value": "0",
            "acknowledged": "0",
            "ns": "461809482",
            "name": "Load average is too high (per CPU load over 1.5 for 5m)",
            "severity": "0",
            "r_eventid": "0",
            "c_eventid": "0",
            "correlationid": "0",
            "userid": "0",
            "cause_eventid": "0",
            "acknowledges": [],
            "opdata": "Load averages(1m 5m 15m): (1.6328 3.0522 2.2515), # of CPUs: 2",
            "suppression_data": [],
            "suppressed": "0",
            "tags": [
                {
                    "tag": "scope",
                    "value": "capacity"
                },
                {
                    "tag": "scope",
                    "value": "performance"
                },
                {
                    "tag": "component",
                    "value": "cpu"
                },
                {
                    "tag": "class",
                    "value": "os"
                },
                {
                    "tag": "target",
                    "value": "linux"
                }
            ],
            "urls": []
        },
        {
            "eventid": "4",
            "source": "0",
            "object": "0",
            "objectid": "22395",
            "clock": "1728657737",
            "value": "1",
            "acknowledged": "1",
            "ns": "460759366",
            "name": "Load average is too high (per CPU load over 1.5 for 5m)",
            "severity": "3",
            "r_eventid": "20",
            "c_eventid": "0",
            "correlationid": "0",
            "userid": "0",
            "cause_eventid": "0",
            "acknowledges": [
                {
                    "acknowledgeid": "1",
                    "userid": "1",
                    "clock": "1728657938",
                    "message": "Testing environment. Please disregard this alert.",
                    "action": "38",
                    "old_severity": "0",
                    "new_severity": "0",
                    "suppress_until": "1728744338",
                    "taskid": "0",
                    "username": "Admin",
                    "name": "Zabbix",
                    "surname": "Administrator"
                }
            ],
            "opdata": "Load averages(1m 5m 15m): (1.6328 3.0522 2.2515), # of CPUs: 2",
            "suppression_data": [
                {
                    "maintenanceid": "0",
                    "suppress_until": "1728744338",
                    "userid": "1"
                }
            ],
            "suppressed": "1",
            "tags": [
                {
                    "tag": "scope",
                    "value": "capacity"
                },
                {
                    "tag": "scope",
                    "value": "performance"
                },
                {
                    "tag": "component",
                    "value": "cpu"
                },
                {
                    "tag": "class",
                    "value": "os"
                },
                {
                    "tag": "target",
                    "value": "linux"
                }
            ],
            "urls": []
        }
    ],
    "id": 1
}
```

[comment]: # ({/70ce5d87-7bd1e923})

[comment]: # ({c27f3195-adbe5436})
#### Recuperando eventos por período de tempo

Recupere todos os eventos que foram criados entre 17 e 18 de outubro de 2012, em ordem cronológica inversa.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "event.get",
    "params": {
        "output": "extend",
        "time_from": "1350432000",
        "time_till": "1350518400",
        "sortfield": ["clock", "eventid"],
        "sortorder": "DESC"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "eventid": "20617",
            "source": "0",
            "object": "0",
            "objectid": "14282",
            "clock": "1350477816",
            "value": "1",
            "acknowledged": "0",
            "ns": "0",
            "name": "Less than 25% free in the history cache",
            "severity": "3",
            "r_eventid": "0",
            "c_eventid": "0",
            "correlationid": "0",
            "userid": "0",
            "cause_eventid": "0",
            "opdata": "",
            "suppressed": "0",
            "urls": []
        },
        {
            "eventid": "20616",
            "source": "0",
            "object": "0",
            "objectid": "14281",
            "clock": "1350477814",
            "value": "0",
            "acknowledged": "0",
            "ns": "0",
            "name": "Zabbix trapper processes more than 75% busy",
            "severity": "0",
            "r_eventid": "0",
            "c_eventid": "0",
            "correlationid": "0",
            "userid": "0",
            "cause_eventid": "0",
            "opdata": "",
            "suppressed": "0",
            "urls": []
        },
        {
            "eventid": "20615",
            "source": "0",
            "object": "0",
            "objectid": "14281",
            "clock": "1350477541",
            "value": "1",
            "acknowledged": "0",
            "ns": "0",
            "name": "Zabbix trapper processes more than 75% busy",
            "severity": "3",
            "r_eventid": "20616",
            "c_eventid": "0",
            "correlationid": "0",
            "userid": "0",
            "cause_eventid": "0",
            "opdata": "",
            "suppressed": "0",
            "urls": []
        }
    ],
    "id": 1
}
```

[comment]: # ({/c27f3195-adbe5436})

[comment]: # ({9d95bc7c-by})
#### Recuperando eventos reconhecidos por um usuário específico

Recuperando eventos reconhecidos pelo usuário com ID=10

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "event.get",
    "params": {
        "output": "extend",
        "action": 2,
        "action_userids": [10],
        "selectAcknowledges": ["userid", "action"],
        "sortfield": ["eventid"],
        "sortorder": "DESC"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "eventid": "503",
            "source": "0",
            "object": "0",
            "objectid": "23162",
            "clock": "1747212236",
            "value": "1",
            "acknowledged": "1",
            "ns": "413470863",
            "name": "Number of installed packages has been changed",
            "severity": "2",
            "r_eventid": "0",
            "c_eventid": "0",
            "correlationid": "0",
            "userid": "0",
            "cause_eventid": "0",
            "acknowledges": [
                {
                    "userid": "10",
                    "action": "2"
                }
            ],
            "opdata": "",
            "suppressed": "0",
            "urls": []
        }
    ],
    "id": 1
}
```

[comment]: # ({/9d95bc7c-by})

[comment]: # ({dda34e08-5c2aeeb7})
#### Recuperando triggers principais com contagem de eventos de problema

Recupere as 5 triggers principais que possuem severidades "Aviso", "Média", "Alta" ou "Desastre", juntamente com o número de eventos de problema dentro de um período de tempo especificado.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "event.get",
    "params": {
        "countOutput": true,
        "groupBy": "objectid",
        "source": 0,
        "object": 0,
        "value": 1,
        "time_from": 1672531200,
        "time_till": 1677628800,
        "trigger_severities": [2, 3, 4, 5],
        "sortfield": ["rowscount"],
        "sortorder": "DESC",
        "limit": 5
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "objectid": "232124",
            "rowscount": "27"
        },
        {
            "objectid": "29055",
            "rowscount": "23"
        },
        {
            "objectid": "253731",
            "rowscount": "18"
        },
        {
            "objectid": "254062",
            "rowscount": "11"
        },
        {
            "objectid": "23216",
            "rowscount": "7"
        }
    ],
    "id": 1
}
```

[comment]: # ({/dda34e08-5c2aeeb7})

[comment]: # ({ac13b9c8-c6eb3ba0})
### Veja também

- [Alerta](/manual/api/reference/alert/object#alert)
- [Item](/manual/api/reference/item/object#item)
- [Host](/manual/api/reference/host/object#host)
- [Regra LLD](/manual/api/reference/discoveryrule/object#lld-rule)
- [Serviço](/manual/api/reference/service/object#service)
- [Trigger](/manual/api/reference/trigger/object#trigger)

[comment]: # ({/ac13b9c8-c6eb3ba0})

[comment]: # ({f85dc7ca-f85dc7ca})
### Fonte

CEvent::get() em *ui/include/classes/api/services/CEvent.php*.

[comment]: # ({/f85dc7ca-f85dc7ca})
