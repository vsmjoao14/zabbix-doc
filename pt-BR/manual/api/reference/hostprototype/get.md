[comment]: # ({31d5554a-31d5554a})
# hostprototype.get

[comment]: # ({/31d5554a-31d5554a})

[comment]: # ({890d6bdb-d1534f8a})
### Descrição

`integer/array hostprototype.get(object parameters)`

O método permite recuperar protótipos de host de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/890d6bdb-d1534f8a})

[comment]: # ({68202f83-0d6ab1f2})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hostids|ID/array|Retorna apenas protótipos de host com os IDs fornecidos.|
|discoveryids|ID/array|Retorna apenas protótipos de host que pertencem às regras LLD fornecidas.|
|inherited|boolean|Se definido como `true`, retorna apenas itens herdados de um template.|
|selectDiscoveryRule|query|Retorna uma propriedade [`discoveryRule`](/manual/api/reference/discoveryrule/object#lld-rule) com a regra LLD à qual o protótipo de host pertence.|
|selectInterfaces|query|Retorna uma propriedade [`interfaces`](/manual/api/reference/hostprototype/object#custom-interface) com as interfaces personalizadas do protótipo de host.|
|selectGroupLinks|query|Retorna uma propriedade [`groupLinks`](/manual/api/reference/hostprototype/object#group-link) com os links de grupo do protótipo de host.|
|selectGroupPrototypes|query|Retorna uma propriedade [`groupPrototypes`](/manual/api/reference/hostprototype/object#group-prototype) com os protótipos de grupo do protótipo de host.|
|selectMacros|query|Retorna uma propriedade [`macros`](/manual/api/reference/usermacro/object) com as macros do protótipo de host.|
|selectParentHost|query|Retorna uma propriedade [`parentHost`](/manual/api/reference/host/object) com o host ao qual o protótipo de host pertence.|
|selectTags|query|Retorna uma propriedade [`tags`](/manual/api/reference/hostprototype/object#host-prototype-tag) com as tags do protótipo de host.|
|selectTemplates|query|Retorna uma propriedade [`templates`](/manual/api/reference/template/object) com os templates vinculados ao protótipo de host.<br><br>Suporta `count`.|
|sortfield|string/array|Classifica o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `hostid`, `host`, `name`, `status`, `discovered`.|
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

[comment]: # ({/68202f83-0d6ab1f2})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- uma matriz de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({aee94c7e-a91c8b17})
#### Recuperando protótipos de host de uma regra LLD

Recupere todos os protótipos de host, seus links de grupo, protótipos de grupo e tags de uma regra LLD.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "hostprototype.get",
    "params": {
        "output": "extend",
        "selectInterfaces": "extend",
        "selectGroupLinks": "extend",
        "selectGroupPrototypes": "extend",
        "selectTags": "extend",
        "discoveryids": "23554"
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
            "hostid": "10092",
            "host": "{#HV.UUID}",
            "name": "{#HV.UUID}",
            "status": "0",
            "templateid": "0",
            "discover": "0",
            "custom_interfaces": "1",
            "inventory_mode": "-1",
            "groupLinks": [
                {
                    "group_prototypeid": "4",
                    "hostid": "10092",
                    "groupid": "7",
                    "templateid": "0"
                }
            ],
            "groupPrototypes": [
                {
                    "group_prototypeid": "7",
                    "hostid": "10092",
                    "name": "{#CLUSTER.NAME}",
                    "templateid": "0"
                }
            ],
            "tags": [
                {
                    "tag": "datacenter",
                    "value": "{#DATACENTER.NAME}"
                },
                {
                    "tag": "instance-type",
                    "value": "{#INSTANCE_TYPE}"
                }
            ],
            "interfaces": [
                {
                    "main": "1",
                    "type": "2",
                    "useip": "1",
                    "ip": "127.0.0.1",
                    "dns": "",
                    "port": "161",
                    "details": {
                        "version": "2",
                        "bulk": "1",
                        "community": "{$SNMP_COMMUNITY}",
                        "max_repetitions": "10"
                    }
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/aee94c7e-a91c8b17})

[comment]: # ({9c954a82-749ec170})
### Veja também

-   [Vínculo de grupo](object#group-link)
-   [Protótipo de grupo](object#group-prototype)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)

[comment]: # ({/9c954a82-749ec170})

[comment]: # ({437ab274-437ab274})
### Fonte

CHostPrototype::get() in
*ui/include/classes/api/services/CHostPrototype.php*.

[comment]: # ({/437ab274-437ab274})
