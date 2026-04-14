[comment]: # ({2587902b-2587902b})
# service.get

[comment]: # ({/2587902b-2587902b})

[comment]: # ({8223dd96-bfd5de7f})
### Descrição

`integer/array service.get(object parameters)`

O método permite recuperar serviços de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/8223dd96-bfd5de7f})

[comment]: # ({916c982e-e7637a1d})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|serviceids|ID/array|Retorna apenas os serviços com os IDs fornecidos.|
|parentids|ID/array|Retorna apenas os serviços que estão vinculados aos serviços pai fornecidos.|
|deep\_parentids|flag|Retorna todos os serviços filhos diretos e indiretos. Usado junto com `parentids`.|
|childids|ID/array|Retorna apenas os serviços que estão vinculados aos serviços filhos fornecidos.|
|evaltype|integer|[Método de avaliação](/manual/web_interface/frontend_sections/services/service#using-filter) da tag.<br><br>Valores possíveis:<br>0 - *(padrão)* E/OU;<br>2 - OU.|
|tags|object/array|Retorna apenas os serviços com as tags fornecidas.<br>Formato: `[{"tag": "<tag>", "value": "<value>", "operator": "<operator>"}, ...]`.<br>Um array vazio retorna todos os serviços.<br><br>Valores possíveis para o [operador](/manual/web_interface/frontend_sections/services/service#using-filter):<br>0 - *(padrão)* Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Não é igual;<br>4 - Existe;<br>5 - Não existe.|
|problem\_tags|object/array|Retorna apenas os serviços com as tags de problema fornecidas.<br>Formato: `[{"tag": "<tag>", "value": "<value>", "operator": "<operator>"}, ...]`.<br>Um array vazio retorna todos os serviços.<br><br>Valores possíveis para o [operador](/manual/web_interface/frontend_sections/services/service#using-filter):<br>0 - *(padrão)* Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Não é igual;<br>4 - Existe;<br>5 - Não existe.|
|without\_problem\_tags|flag|Retorna apenas os serviços sem tags de problema.|
|slaids|ID/array|Retorna apenas os serviços que estão vinculados ao(s) SLA(s) específico(s).|
|selectChildren|query|Retorna uma propriedade `children` com os [serviços filhos](/manual/it_services/service_tree).<br><br>Suporta `count`.|
|selectParents|query|Retorna uma propriedade `parents` com os [serviços pai](/manual/it_services/service_tree).<br><br>Suporta `count`.|
|selectTags|query|Retorna uma propriedade [`tags`](/manual/api/reference/service/object#service-tag) com as tags do serviço.<br><br>Suporta `count`.|
|selectProblemEvents|query|Retorna uma propriedade `problem_events` com um array de objetos de eventos de problema.<br><br>O objeto de evento de problema possui as seguintes propriedades:<br>`eventid` - `(ID)` ID do evento;<br>`severity` - `(string)` Gravidade atual do evento;<br>`name` - `(string)` Nome resolvido do evento.<br><br>Suporta `count`.|
|selectProblemTags|query|Retorna uma propriedade [`problem_tags`](/manual/api/reference/service/object#problem-tag) com as tags de problema.<br><br>Suporta `count`.|
|selectStatusRules|query|Retorna uma propriedade [`status_rules`](/manual/api/reference/service/object#status-rule) com as regras de status.<br><br>Suporta `count`.|
|selectStatusTimeline|object/array|Retorna uma propriedade `status_timeline` contendo as mudanças de estado do serviço para os períodos fornecidos.<br><br>Formato `[{"period_from": "<period_from>", "period_to": "<period_to>"}, ...]` - `period_from` sendo a data de início (inclusiva; timestamp inteiro) e `period_to` sendo a data de término (exclusiva; timestamp inteiro) para o período de interesse.<br><br>Retorna um array de entradas contendo uma propriedade `start_value` e um array [`alarms`](/manual/api/reference/service/object#service-alarm) para as mudanças de estado dentro dos períodos especificados.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `serviceid`, `name`, `status`, `sortorder`, `created_at`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|filter|object|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|

[comment]: # ({/916c982e-e7637a1d})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno  
  
`(integer/array)` Retorna:  
  
- uma matriz de objetos;  
- a contagem de objetos recuperados, se o parâmetro `countOutput` foi usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({61781c0a-cd4e4011})
#### Recuperando todos os serviços

Recupere todos os dados sobre todos os serviços e suas dependências.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "service.get",
    "params": {
        "output": "extend",
        "selectChildren": "extend",
        "selectParents": ["serviceid", "name"]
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
            "serviceid": "1",
            "name": "Zabbix cluster",
            "status": "-1",
            "algorithm": "2",
            "sortorder": "0",
            "weight": "0",
            "propagation_rule": "0",
            "propagation_value": "0",
            "description": "",
            "uuid": "8d77bd91b62347e4b79382912eb5df95",
            "created_at": "1761742392",
            "readonly": false,
            "parents": [],
            "children": [
                {
                    "serviceid": "2",
                    "name": "Zabbix server node 1",
                    "status": "-1",
                    "algorithm": "2",
                    "sortorder": "0",
                    "weight": "0",
                    "propagation_rule": "0",
                    "propagation_value": "0",
                    "description": "",
                    "uuid": "195911d26d7f4e218d6217079bcd5929",
                    "created_at": "1761742623",
                    "readonly": false
                },
                {
                    "serviceid": "3",
                    "name": "Zabbix server node 2",
                    "status": "-1",
                    "algorithm": "2",
                    "sortorder": "0",
                    "weight": "0",
                    "propagation_rule": "0",
                    "propagation_value": "0",
                    "description": "",
                    "uuid": "9fc659a30fe244f690dff25fc2a9db5c",
                    "created_at": "1761742654",
                    "readonly": false
                }
            ]
        },
        {
            "serviceid": "2",
            "name": "Zabbix server node 1",
            "status": "-1",
            "algorithm": "2",
            "sortorder": "0",
            "weight": "0",
            "propagation_rule": "0",
            "propagation_value": "0",
            "description": "",
            "uuid": "195911d26d7f4e218d6217079bcd5929",
            "created_at": "1761742623",
            "readonly": false,
            "parents": [
                {
                    "serviceid": "1",
                    "name": "Zabbix cluster"
                }
            ],
            "children": []
        },
        {
            "serviceid": "3",
            "name": "Zabbix server node 2",
            "status": "-1",
            "algorithm": "2",
            "sortorder": "0",
            "weight": "0",
            "propagation_rule": "0",
            "propagation_value": "0",
            "description": "",
            "uuid": "9fc659a30fe244f690dff25fc2a9db5c",
            "created_at": "1761742654",
            "readonly": false,
            "parents": [
                {
                    "serviceid": "1",
                    "name": "Zabbix cluster"
                }
            ],
            "children": []
        }
    ],
    "id": 1
}
```

[comment]: # ({/61781c0a-cd4e4011})

[comment]: # ({05e3cf18-05e3cf18})
### Fonte

CService::get() in *ui/include/classes/api/services/CService.php*.

[comment]: # ({/05e3cf18-05e3cf18})
