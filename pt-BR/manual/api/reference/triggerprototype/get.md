[comment]: # ({c7072ca6-c7072ca6})
# triggerprototype.get

[comment]: # ({/c7072ca6-c7072ca6})

[comment]: # ({1e3ce6d6-12701833})
### Descrição

`integer/array triggerprototype.get(object parameters)`

O método permite recuperar protótipos de trigger de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/1e3ce6d6-12701833})

[comment]: # ({9b9fb5f8-14171778})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|active|flag|Retorna apenas protótipos de trigger habilitados que pertencem a hosts monitorados.|
|discoveryids|ID/array|Retorna apenas protótipos de trigger que pertencem às regras LLD fornecidas.|
|functions|string/array|Retorna apenas triggers que usam as funções fornecidas.<br><br>Consulte a página [Funções suportadas](/manual/appendix/functions) para obter uma lista de funções suportadas.|
|group|string|Retorna apenas protótipos de trigger que pertencem a hosts ou templates dos grupos de hosts ou grupos de templates com o nome fornecido.|
|groupids|ID/array|Retorna apenas protótipos de trigger que pertencem a hosts ou templates dos grupos de hosts ou grupos de templates fornecidos.|
|host|string|Retorna apenas protótipos de trigger que pertencem a hosts com o nome fornecido.|
|hostids|ID/array|Retorna apenas protótipos de trigger que pertencem aos hosts fornecidos.|
|inherited|boolean|Se definido como `true`, retorna apenas protótipos de trigger herdados de um template.|
|maintenance|boolean|Se definido como `true`, retorna apenas protótipos de trigger habilitados que pertencem a hosts em manutenção.|
|min\_severity|integer|Retorna apenas protótipos de trigger com severidade maior ou igual à severidade fornecida.|
|monitored|flag|Retorna apenas protótipos de trigger habilitados que pertencem a hosts monitorados e contêm apenas items habilitados.|
|templated|boolean|Se definido como `true`, retorna apenas protótipos de trigger que pertencem a templates.|
|templateids|ID/array|Retorna apenas protótipos de trigger que pertencem aos templates fornecidos.|
|triggerids|ID/array|Retorna apenas protótipos de trigger com os IDs fornecidos.|
|expandExpression|flag|Expande funções e macros na expressão do trigger.|
|selectDependencies|query|Retorna protótipos de trigger e triggers dos quais o protótipo de trigger depende na propriedade `dependencies`.|
|selectDiscoveryRule|query|Retorna a [regra LLD](/manual/api/reference/discoveryrule/object) à qual o protótipo de trigger pertence na propriedade `discoveryRule`.|
|selectFunctions|query|Retorna funções usadas no protótipo de trigger na propriedade `functions`.<br><br>Os objetos de função representam as funções usadas na expressão do trigger e possuem as seguintes propriedades:<br>`functionid` - `(ID)` ID da função;<br>`itemid` - `(ID)` ID do item usado na função;<br>`function` - `(string)` nome da função;<br>`parameter` - `(string)` parâmetro passado para a função. O parâmetro de consulta é substituído pelo símbolo `$` na string retornada.|
|selectHostGroups|query|Retorna os grupos de hosts aos quais o protótipo de trigger pertence na propriedade [`hostgroups`](/manual/api/reference/hostgroup/object).|
|selectHosts|query|Retorna os hosts aos quais o protótipo de trigger pertence na propriedade [`hosts`](/manual/api/reference/host/object).|
|selectItems|query|Retorna items e protótipos de item usados no protótipo de trigger na propriedade [`items`](/manual/api/reference/item/object).|
|selectTags|query|Retorna as tags do protótipo de trigger na propriedade [`tags`](/manual/api/reference/triggerprototype/object#trigger-prototype-tag).|
|selectTemplateGroups|query|Retorna os grupos de templates aos quais o protótipo de trigger pertence na propriedade [`templategroups`](/manual/api/reference/templategroup/object).|
|filter|object|Retorna apenas os resultados que correspondem exatamente ao filtro fornecido.<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são um único valor ou um array de valores a serem correspondidos.<br><br>Não suporta propriedades do tipo de dado `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Suporta propriedades adicionais:<br>`host` - nome técnico do host ao qual o protótipo de trigger pertence;<br>`hostid` - ID do host ao qual o protótipo de trigger pertence.|
|limitSelects|integer|Limita o número de registros retornados por subconsultas.<br><br>Aplica-se às seguintes subconsultas:<br>`selectHosts` - os resultados serão classificados por `host`.|
|sortfield|string/array|Classifica o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `triggerid`, `description`, `status`, `priority`, `discovered`.|
|countOutput|boolean|Estes parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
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
|selectGroups<br>(obsoleto)|query|Este parâmetro está obsoleto, use `selectHostGroups` ou `selectTemplateGroups` em vez disso.<br>Retorna os grupos de hosts e grupos de templates aos quais o protótipo de trigger pertence na propriedade `groups`.|

[comment]: # ({/9b9fb5f8-14171778})

[comment]: # ({07ca11ca-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

-   um array de objetos;
-   a contagem de objetos recuperados, se o parâmetro `countOutput` tiver sido usado.

[comment]: # ({/07ca11ca-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({8756baad-81de28c1})
#### Recuperar protótipos de trigger de uma regra LLD

Recupere todos os protótipos de trigger e suas funções de uma regra LLD.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "triggerprototype.get",
    "params": {
        "output": "extend",
        "selectFunctions": "extend",
        "discoveryids": "22450"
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
            "triggerid": "13272",
            "expression": "{12598}<20",
            "description": "Free inodes is less than 20% on volume {#FSNAME}",
            "url": "",
            "status": "0",
            "value": "0",
            "priority": "2",
            "lastchange": "0",
            "comments": "",
            "error": "",
            "templateid": "0",
            "type": "0",
            "state": "0",
            "flags": "2",
            "recovery_mode": "0",
            "recovery_expression": "",
            "correlation_mode": "0",
            "correlation_tag": "",
            "manual_close": "0",
            "opdata": "",
            "discover": "0",
            "event_name": "",
            "uuid": "6ce467d05e8745409a177799bed34bb3",
            "url_name": "",
            "functions": [
                {
                    "functionid": "12598",
                    "itemid": "22454",
                    "parameter": "$",
                    "function": "last"
                }
            ]
        },
        {
            "triggerid": "13266",
            "expression": "{13500}<20",
            "description": "Free disk space is less than 20% on volume {#FSNAME}",
            "url": "",
            "status": "0",
            "value": "0",
            "priority": "2",
            "lastchange": "0",
            "comments": "",
            "error": "",
            "templateid": "0",
            "type": "0",
            "state": "0",
            "flags": "2",
            "recovery_mode": "0",
            "recovery_expression": "",
            "correlation_mode": "0",
            "correlation_tag": "",
            "manual_close": "0",
            "opdata": "",
            "discover": "0",
            "event_name": "",
            "uuid": "74a1fc62bfe24b7eabe4e244c70dc384",
            "url_name": "",
            "functions": [
                {
                    "functionid": "13500",
                    "itemid": "22686",
                    "parameter": "$",
                    "function": "last"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/8756baad-81de28c1})

[comment]: # ({af95a04d-2cb80f2d})
#### Recuperando um protótipo de trigger específico com tags

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "triggerprototype.get",
    "params": {
        "output": [
            "triggerid",
            "description"
        ],
        "selectTags": "extend",
        "triggerids": [
            "17373"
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
            "triggerid": "17373",
            "description": "Free disk space is less than 20% on volume {#FSNAME}",
            "tags": [
                {
                    "tag": "volume",
                    "value": "{#FSNAME}"
                },
                {
                    "tag": "type",
                    "value": "{#FSTYPE}"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/af95a04d-2cb80f2d})

[comment]: # ({cf0cf439-222d46a0})
### Veja também

-   [Regra de descoberta](/manual/api/reference/discoveryrule/object#discovery-rule)
-   [Item](/manual/api/reference/item/object#item)
-   [Host](/manual/api/reference/host/object#host)
-   [Grupo de hosts](/manual/api/reference/hostgroup/object#host-group)
-   [Grupo de templates](/manual/api/reference/templategroup/object#template-group)

[comment]: # ({/cf0cf439-222d46a0})

[comment]: # ({526ca55d-1136c1c7})
### Fonte

CTriggerPrototype::get() em *ui/include/classes/api/services/CTriggerPrototype.php*.

[comment]: # ({/526ca55d-1136c1c7})
