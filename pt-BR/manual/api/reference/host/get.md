[comment]: # ({65bbffce-65bbffce})
# host.get

[comment]: # ({/65bbffce-65bbffce})

[comment]: # ({54619a1f-93035b19})
### Descrição

`integer/array host.get(object parameters)`

O método permite recuperar hosts de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/54619a1f-93035b19})

[comment]: # ({0d4518a7-77a8fabb})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupids|ID/array|Retorna apenas hosts que pertencem aos grupos informados.|
|dserviceids|ID/array|Retorna apenas hosts que estão relacionados aos serviços descobertos informados.|
|graphids|ID/array|Retorna apenas hosts que possuem os gráficos informados.|
|hostids|ID/array|Retorna apenas hosts com os IDs de host informados.|
|httptestids|ID/array|Retorna apenas hosts que possuem as verificações web informadas.|
|interfaceids|ID/array|Retorna apenas hosts que usam as interfaces informadas.|
|itemids|ID/array|Retorna apenas hosts que possuem os items informados.|
|maintenanceids|ID/array|Retorna apenas hosts que são afetados pelas manutenções informadas.|
|monitored\_hosts|flag|Retorna apenas hosts monitorados.|
|proxyids|ID/array|Retorna apenas hosts que são monitorados pelos proxies informados.|
|proxy_groupids|ID/array|Retorna apenas hosts que são monitorados pelos grupos de proxy informados.|
|templated\_hosts|flag|Retorna hosts e templates.|
|templateids|ID/array|Retorna apenas hosts que estão vinculados aos templates informados.|
|triggerids|ID/array|Retorna apenas hosts que possuem os triggers informados.|
|with\_items|flag|Retorna apenas hosts que possuem items.<br><br>Sobrescreve os parâmetros `with_monitored_items` e `with_simple_graph_items`.|
|with\_item\_prototypes|flag|Retorna apenas hosts que possuem protótipos de item.<br><br>Sobrescreve o parâmetro `with_simple_graph_item_prototypes`.|
|with\_simple\_graph\_item\_prototypes|flag|Retorna apenas hosts que possuem protótipos de item, que estão habilitados para criação e possuem tipo de informação numérica.|
|with\_graphs|flag|Retorna apenas hosts que possuem gráficos.|
|with\_graph\_prototypes|flag|Retorna apenas hosts que possuem protótipos de gráfico.|
|with\_httptests|flag|Retorna apenas hosts que possuem verificações web.<br><br>Sobrescreve o parâmetro `with_monitored_httptests`.|
|with\_monitored\_httptests|flag|Retorna apenas hosts que possuem verificações web habilitadas.|
|with\_monitored\_items|flag|Retorna apenas hosts que possuem items habilitados.<br><br>Sobrescreve o parâmetro `with_simple_graph_items`.|
|with\_monitored\_triggers|flag|Retorna apenas hosts que possuem triggers habilitados. Todos os items usados no trigger também devem estar habilitados.|
|with\_simple\_graph\_items|flag|Retorna apenas hosts que possuem items com tipo de informação numérica.|
|with\_triggers|flag|Retorna apenas hosts que possuem triggers.<br><br>Sobrescreve o parâmetro `with_monitored_triggers`.|
|withProblemsSuppressed|boolean|Se definido como `true`, retorna apenas hosts com problemas suprimidos.|
|evaltype|integer|[Método de avaliação](/manual/web_interface/frontend_sections/data_collection/hosts#using-filter) da tag.<br><br>Valores possíveis:<br>0 - *(padrão)* E/Ou;<br>2 - Ou.|
|severities|integer/array|Retorna hosts que possuem apenas problemas com as severidades informadas. Aplica-se apenas se o objeto do problema for trigger.|
|tags|object/array|Retorna apenas hosts com as tags informadas.<br>Formato: `[{"tag": "<tag>", "value": "<value>", "operator": "<operator>"}, ...]`.<br>Um array vazio retorna todos os hosts.<br><br>Valores possíveis para [operator](/manual/web_interface/frontend_sections/data_collection/hosts#using-filter):<br>0 - *(padrão)* Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Diferente;<br>4 - Existe;<br>5 - Não existe.|
|inheritedTags|boolean|Retorna hosts que possuem as `tags` informadas também em todos os seus templates vinculados.<br><br>Valores possíveis:<br>`true` - os templates vinculados também devem possuir as `tags` informadas;<br>`false` - *(padrão)* as tags dos templates vinculados são ignoradas.|
|selectDiscoveries|query|Retorna uma propriedade [`discoveries`](/manual/api/reference/discoveryrule/object) com as regras de descoberta de baixo nível do host.<br><br>Suporta `count`.|
|selectDiscoveryRule|query|Retorna uma propriedade [`discoveryRule`](/manual/api/reference/discoveryrule/object) com a regra de descoberta de baixo nível que criou o host (a partir do protótipo de host no monitoramento VMware).|
|selectGraphs|query|Retorna uma propriedade [`graphs`](/manual/api/reference/graph/object) com os gráficos do host.<br><br>Suporta `count`.|
|selectHostDiscovery|query|Retorna uma propriedade `hostDiscovery` com os dados do objeto de descoberta de host.<br><br>O objeto de descoberta de host vincula um host descoberto a um protótipo de host ou protótipos de host a uma regra LLD e possui as seguintes propriedades:<br>`host` - *(string)* host do protótipo de host;<br>`hostid` - *(string)* ID do host descoberto ou protótipo de host;<br>`parent_hostid` - *(string)* ID do protótipo de host a partir do qual o host foi criado;<br>`parent_itemid` - *(string)* ID da regra LLD que criou o host descoberto;<br>`lastcheck` - *(timestamp)* hora em que o host foi descoberto pela última vez;<br>`status` - *(int)* status da descoberta do host:<br>0 - *(padrão)* host foi descoberto,<br>1 - host não é mais descoberto;<br>`ts_delete` - *(timestamp)* hora em que um host que não é mais descoberto será excluído;<br>`ts_disable` - *(timestamp)* hora em que um host que não é mais descoberto será desabilitado;<br>`disable_source` - *(int)* indicador se o host foi desabilitado por uma regra LLD ou manualmente:<br>0 - *(padrão)* desabilitado automaticamente,<br>1 - desabilitado por uma regra LLD.|
|selectHostGroups|query|Retorna uma propriedade [`hostgroups`](/manual/api/reference/hostgroup/object) com os dados dos grupos de host aos quais o host pertence.|
|selectHttpTests|query|Retorna uma propriedade [`httpTests`](/manual/api/reference/httptest/object) com os cenários web do host.<br><br>Suporta `count`.|
|selectInterfaces|query|Retorna uma propriedade [`interfaces`](/manual/api/reference/hostinterface/object) com as interfaces do host.<br><br>Suporta `count`.|
|selectInventory|query|Retorna uma propriedade [`inventory`](/manual/api/reference/host/object#host-inventory) com os dados de inventário do host.|
|selectItems|query|Retorna uma propriedade [`items`](/manual/api/reference/item/object) com os items do host.<br><br>Suporta `count`.|
|selectMacros|query|Retorna uma propriedade [`macros`](/manual/api/reference/usermacro/object) com as macros do host.|
|selectParentTemplates|query|Retorna uma propriedade `parentTemplates` com os [templates](/manual/api/reference/template/object) aos quais o host está vinculado.<br><br>Além dos campos do objeto Template, contém `link_type` - `(integer)` a forma como o template está vinculado ao host.<br>Valores possíveis:<br>0 - *(padrão)* vinculado manualmente;<br>1 - vinculado automaticamente por LLD.<br><br>Suporta `count`.|
|selectDashboards|query|Retorna uma propriedade [`dashboards`](/manual/api/reference/templatedashboard/object).<br><br>Suporta `count`.|
|selectTags|query|Retorna uma propriedade [`tags`](/manual/api/reference/host/object#host-tag) com as tags do host.|
|selectInheritedTags|query|Retorna uma propriedade [`inheritedTags`](/manual/api/reference/host/object#host-tag) com as tags que estão em todos os templates vinculados ao host.|
|selectTriggers|query|Retorna uma propriedade [`triggers`](/manual/api/reference/trigger/object) com os triggers do host.<br><br>Suporta `count`.|
|selectValueMaps|query|Retorna uma propriedade [`valuemaps`](/manual/api/reference/valuemap/object) com os mapas de valores do host.|
|filter|object|Retorna apenas os resultados que correspondem exatamente ao filtro informado.<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são um único valor ou um array de valores para comparar.<br><br>Não suporta propriedades do tipo de dado `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Suporta propriedades adicionais: propriedades de [interface de host](/manual/api/reference/hostinterface/object#host-interface-object).|
|limitSelects|integer|Limita o número de registros retornados por subconsultas.<br><br>Aplica-se às seguintes subconsultas:<br>`selectParentTemplates` - os resultados serão ordenados por `host`;<br>`selectInterfaces`;<br>`selectItems` - ordenados por `name`;<br>`selectDiscoveries` - ordenados por `name`;<br>`selectTriggers` - ordenados por `description`;<br>`selectGraphs` - ordenados por `name`;<br>`selectDashboards` - ordenados por `name`.|
|search|object|Retorna resultados que correspondam ao padrão informado (case-insensitive).<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são strings para pesquisar. Se nenhuma opção adicional for informada, será realizada uma busca `LIKE "%…%"`.<br><br>Suporta apenas propriedades dos tipos de dado `string` e `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Suporta propriedades adicionais: propriedades de [interface de host](/manual/api/reference/hostinterface/object#host-interface-object).|
|searchInventory|object|Retorna hosts que possuem dados de inventário que correspondam ao padrão informado (case-insensitive).<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são strings para pesquisar. Se nenhuma opção adicional for informada, será realizada uma busca `LIKE "%…%"`.<br><br>Suporta apenas propriedades dos tipos de dado `string` e `text` [data type](/manual/api/reference_commentary#data-types).|
|sortfield|string/array|Ordena o resultado pelas propriedades informadas.<br><br>Valores possíveis: `hostid`, `host`, `name`, `status`.|
|countOutput|boolean|Esses parâmetros estão descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|
|selectGroups<br>(obsoleto)|query|Este parâmetro está obsoleto, por favor use `selectHostGroups`.<br>Retorna uma propriedade [`groups`](/manual/api/reference/hostgroup/object) com os dados dos grupos de host aos quais o host pertence.|

[comment]: # ({/0d4518a7-77a8fabb})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- uma matriz de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
#### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({bdf49605-c6ea3cce})
#### Recuperando dados pelo nome

Recupere todos os dados sobre dois hosts chamados "Zabbix server" e "Linux server".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "filter": {
            "host": [
                "Zabbix server",
                "Linux server"
            ]
        }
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
            "hostid": "10160",
            "proxyid": "0",
            "host": "Zabbix server",
            "status": "0",
            "ipmi_authtype": "-1",
            "ipmi_privilege": "2",
            "ipmi_username": "",
            "ipmi_password": "",
            "maintenanceid": "0",
            "maintenance_status": "0",
            "maintenance_type": "0",
            "maintenance_from": "0",
            "name": "Zabbix server",
            "flags": "0",
            "description": "The Zabbix monitoring server.",
            "tls_connect": "1",
            "tls_accept": "1",
            "tls_issuer": "",
            "tls_subject": "",
            "proxy_groupid": "0",
            "monitored_by": "0",
            "inventory_mode": "1",
            "active_available": "1",
            "assigned_proxyid": "0"
        },
        {
            "hostid": "10167",
            "proxyid": "0",
            "host": "Linux server",
            "status": "0",
            "ipmi_authtype": "-1",
            "ipmi_privilege": "2",
            "ipmi_username": "",
            "ipmi_password": "",
            "maintenanceid": "0",
            "maintenance_status": "0",
            "maintenance_type": "0",
            "maintenance_from": "0",
            "name": "Linux server",
            "flags": "0",
            "description": "",
            "tls_connect": "1",
            "tls_accept": "1",
            "tls_issuer": "",
            "tls_subject": "",
            "proxy_groupid": "0",
            "monitored_by": "0",
            "inventory_mode": "1",
            "active_available": "1",
            "assigned_proxyid": "0"
        }
    ],
    "id": 1
}
```

[comment]: # ({/bdf49605-c6ea3cce})

[comment]: # ({8d87c206-9078aff7})
#### Recuperando grupos de hosts

Recupere os grupos de hosts dos quais o host "Zabbix server" é membro.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["hostid"],
        "selectHostGroups": "extend",
        "filter": {
            "host": [
                "Zabbix server"
            ]
        }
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
            "hostid": "10085",
            "hostgroups": [
                {
                    "groupid": "2",
                    "name": "Linux servers",
                    "flags": "0",
                    "uuid": "dc579cd7a1a34222933f24f52a68bcd8"
                },
                {
                    "groupid": "4",
                    "name": "Zabbix servers",
                    "flags": "0",
                    "uuid": "6f6799aa69e844b4b3918f779f2abf08"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/8d87c206-9078aff7})

[comment]: # ({3f6d4bdf-59c8a46a})
#### Recuperando templates vinculados

Recupere os IDs e nomes dos templates vinculados ao host "10084".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["hostid"],
        "selectParentTemplates": [
            "templateid",
            "name"
        ],
        "hostids": "10084"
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
            "hostid": "10084",
            "parentTemplates": [
                {
                    "name": "Linux",
                    "templateid": "10001"
                },
                {
                    "name": "Zabbix Server",
                    "templateid": "10047"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/3f6d4bdf-59c8a46a})

[comment]: # ({9a8b8f9f-942e31bf})
#### Recuperando hosts por template

Recupere hosts que tenham o template "10001" (*Linux por Zabbix agent*) vinculado a eles.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["hostid", "name"],
        "templateids": "10001"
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
            "templateid": "10001",
            "hosts": [
                {
                    "hostid": "10084",
                    "name": "Zabbix server"
                },
                {
                    "hostid": "10603",
                    "name": "Host 1"
                },
                {
                    "hostid": "10604",
                    "name": "Host 2"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/9a8b8f9f-942e31bf})

[comment]: # ({63a1e5ba-8be1d99c})
#### Pesquisa por dados de inventário do host

Recupera hosts que contenham "Linux" no campo "OS" do inventário do host.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": [
            "host"
        ],
        "selectInventory": [
            "os"
        ],
        "searchInventory": {
            "os": "Linux"
        }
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
            "hostid": "10084",
            "host": "Zabbix server",
            "inventory": {
                "os": "Linux Ubuntu"
            }
        },
        {
            "hostid": "10107",
            "host": "Linux server",
            "inventory": {
                "os": "Linux Mint"
            }
        }
    ],
    "id": 1
}
```

[comment]: # ({/63a1e5ba-8be1d99c})

[comment]: # ({cfc9b43a-b4e37e5e})
#### Pesquisa por tags de host

Recuperar hosts que possuem a tag "host-name" igual a "linux-server".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["hostid"],
        "selectTags": "extend",
        "evaltype": 0,
        "tags": [
            {
                "tag": "host-name",
                "value": "linux-server",
                "operator": 1
            }
        ]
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
            "hostid": "10085",
            "tags": [
                {
                    "tag": "host-name",
                    "value": "linux-server",
                    "automatic": "0"
                },
                {
                    "tag": "os",
                    "value": "rhel-7",
                    "automatic": "0"
                }
            ]
        }
    ],
    "id": 1
}
```

Recuperar hosts que possuem essas tags não apenas no nível do host, mas também em seus templates pai vinculados.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["name"],
        "tags": [
            {
                "tag": "os",
                "value": "rhel-7",
                "operator": 1
            }
        ],
        "inheritedTags": true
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
            "hostid": "10623",
            "name": "PC room 1"
        },
        {
            "hostid": "10601",
            "name": "Office"
        }
    ],
    "id": 1
}
```

Recuperar hosts excluindo aqueles com a tag "component".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["hostid"],
        "selectTags": "extend",
        "evaltype": 0,
        "tags": [
            {
                "tag": "component",
                "value": "",
                "operator": 5
            }
        ]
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
            "hostid": "10084",
            "tags": [
                {
                    "tag": "class",
                    "value": "os",
                    "automatic": "0"
                },
                {
                    "tag": "target",
                    "value": "linux",
                    "automatic": "0"
                }
            ]
        },
        {
            "hostid": "10629",
            "tags": [
                {
                    "tag": "class",
                    "value": "application",
                    "automatic": "0"
                },
                {
                    "tag": "target",
                    "value": "browser",
                    "automatic": "0"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/cfc9b43a-b4e37e5e})

[comment]: # ({c6c128e0-9ebae84e})
#### Pesquisando host com tags e tags de template

Recupera um host com tags e todas as tags que estão vinculadas aos templates pai.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["name"],
        "hostids": 10502,
        "selectTags": ["tag", "value"],
        "selectInheritedTags": ["tag", "value"]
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
            "hostid": "10502",
            "name": "Desktop",
            "tags": [
                {
                    "tag": "host-name",
                    "value": "linux-server"
                },
                {
                    "tag": "os",
                    "value": "rhel-7"
                }
            ],
            "inheritedTags": [
                {
                    "tag": "class",
                    "value": "os"
                },
                {
                    "tag": "target",
                    "value": "linux"
                },
                {
                    "tag": "os",
                    "value": "rhel-7"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/c6c128e0-9ebae84e})

[comment]: # ({ee33fbef-219d4ee1})
#### Pesquisando hosts por gravidade do problema

Recuperar hosts que possuem problemas de "Desastre".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["name"],
        "severities": 5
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
            "hostid": "10160",
            "name": "Zabbix server"
        }
    ],
    "id": 1
}
```

Recuperar hosts que possuem problemas de "Média" e "Alta" gravidade.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["name"],
        "severities": [3, 4]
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
            "hostid": "20170",
            "name": "Database"
        },
        {
            "hostid": "20183",
            "name": "workstation"
        }
    ],
    "id": 1
}
```

[comment]: # ({/ee33fbef-219d4ee1})

[comment]: # ({2a837857-acb5fe14})
#### Recuperando itens do host

Recupere itens para o host "Zabbix server". A solicitação é limitada às propriedades do item `itemid`, `name` e `status`. Devido ao grande tamanho da resposta, apenas um subconjunto de itens é mostrado no exemplo.

[Solicitação](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.get",
    "params": {
        "output": ["hostid"],
        "selectItems": ["itemid","name","status"],
        "filter": {
            "host": [
                "Zabbix server"
            ]
        }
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
      "hostid": "10084",
      "items": [
        {
          "itemid": "42227",
          "name": "Host name of Zabbix agent running",
          "status": "0"
        },
        {
          "itemid": "42237",
          "name": "Zabbix agent ping",
          "status": "0"
        },
        {
          "itemid": "42250",
          "name": "Version of Zabbix agent running",
          "status": "0"
        },
        {
          "itemid": "42251",
          "name": "Maximum number of open file descriptors",
          "status": "0"
        },
        {
          "itemid": "42252",
          "name": "Maximum number of processes",
          "status": "0"
        },
        {
          "itemid": "69869",
          "name": "Interface enp0s3: Inbound packets discarded",
          "status": "0"
        },
        {
          "itemid": "69870",
          "name": "Interface enp0s3: Inbound packets with errors",
          "status": "0"
        },
        {
          "itemid": "69871",
          "name": "Interface enp0s3: Bits received",
          "status": "0"
        },
        {
          "itemid": "69872",
          "name": "Interface enp0s3: Outbound packets discarded",
          "status": "0"
        },
        {
          "itemid": "69873",
          "name": "Interface enp0s3: Outbound packets with errors",
          "status": "0"
        },
        {
          "itemid": "69874",
          "name": "Interface enp0s3: Bits sent",
          "status": "0"
        },
        {
          "itemid": "42253",
          "name": "Number of processes",
          "status": "0"
        },
        {
          "itemid": "42254",
          "name": "Number of running processes",
          "status": "0"
        },
        {
          "itemid": "42255",
          "name": "System boot time",
          "status": "0"
        }
      ]
    }
  ],
  "id": 1
}
```

[comment]: # ({/2a837857-acb5fe14})

[comment]: # ({fd8058f7-06c7fe93})
### Veja também

-   [Grupo de hosts](/manual/api/reference/hostgroup/object#host-group)
-   [Template](/manual/api/reference/template/object#template)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)
-   [Interface de host](/manual/api/reference/hostinterface/object#host-interface)
-   [Proxy](/manual/api/reference/proxy/object#proxy)
-   [Grupo de proxies](/manual/api/reference/proxygroup/object#proxy-group)

[comment]: # ({/fd8058f7-06c7fe93})

[comment]: # ({55c08f7a-55c08f7a})
### Fonte

CHost::get() em *ui/include/classes/api/services/CHost.php*.

[comment]: # ({/55c08f7a-55c08f7a})
