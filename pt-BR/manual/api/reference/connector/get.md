[comment]: # ({1cabb47e-0fc7ba20})
# Método connector.get

[comment]: # ({/1cabb47e-0fc7ba20})

[comment]: # ({efd10e48-c152f697})
##Descrição

`integer/array connector.get(object parameters)`

O método permite recuperar objetos de conectores de acordo com determinados parâmetros.

:::Nota
Este método só está disponível para usuário do tipo *Super admin*. Permissões para chamar o método podem ser retiradas nas configurações de roles. Veja [User roles] (/manual/web_interface/frontend_sections/users/user_roles) para mais informações.

[comment]: # ({/efd10e48-c152f697})

[comment]: # ({0ecbb97e-b096237f})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|connectorids|ID/array|Retorna apenas os connectors com os IDs fornecidos.|
|selectTags|query|Retorna uma propriedade `tags` com o [filtro de tag](/manual/api/reference/connector/object#tag-filter) do connector.<br><br>Suporta `count`.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `connectorid`, `name`, `data_type`, `status`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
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

[comment]: # ({/0ecbb97e-b096237f})

[comment]: # ({fbd15acf-830d8762})
### Valores de retorno  
  
`(integer/array)` Retorna:  
  
- um array (vetor) de objetos, ou;
- a contagem de objetos recuperados, se o parâmetro `countOutput` foi usado.

[comment]: # ({/fbd15acf-830d8762})

[comment]: # ({b41637d2-122d6c45})
### Exemplos

[comment]: # ({/b41637d2-122d6c45})

[comment]: # ({75b302a6-3a1b6d17})
#### Recuperando todos os conectores

Recupere todos os dados sobre todos os conectores e suas propriedades.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "connector.get",
    "params": {
        "output": "extend",
        "selectTags": ["tag", "operator", "value"],
        "preservekeys": true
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
            "connectorid": "1",
            "name": "Export of item values",
            "protocol": "0",
            "data_type": "0",
            "url": "{$DATA_EXPORT_VALUES_URL}",
            "item_value_type": "31",
            "authtype": "4",
            "username": "{$DATA_EXPORT_VALUES_USERNAME}",
            "password": "{$DATA_EXPORT_VALUES_PASSWORD}",
            "token": "",
            "max_records": "0",
            "max_senders": "4",
            "max_attempts": "2",
            "attempt_interval": "10s",
            "timeout": "10s",
            "http_proxy": "{$DATA_EXPORT_VALUES_PROXY}",
            "verify_peer": "1",
            "verify_host": "1",
            "ssl_cert_file": "{$DATA_EXPORT_VALUES_SSL_CERT_FILE}",
            "ssl_key_file": "{$DATA_EXPORT_VALUES_SSL_KEY_FILE}",
            "ssl_key_password": "",
            "description": "",
            "status": "1",
            "tags_evaltype": "0",
            "tags": [
                {
                    "tag": "component",
                    "operator": "0",
                    "value": "memory"
                }
            ]
        },
        {
            "connectorid": "2",
            "name": "Export of events",
            "protocol": "0",
            "data_type": "1",
            "url": "{$DATA_EXPORT_EVENTS_URL}",
            "item_value_type": "31",
            "authtype": "5",
            "username": "",
            "password": "",
            "token": "{$DATA_EXPORT_EVENTS_BEARER_TOKEN}",
            "max_records": "0",
            "max_senders": "2",
            "max_attempts": "1",
            "attempt_interval": "5s",
            "timeout": "5s",
            "http_proxy": "",
            "verify_peer": "1",
            "verify_host": "1",
            "ssl_cert_file": "",
            "ssl_key_file": "",
            "ssl_key_password": "",
            "description": "",
            "status": "1",
            "tags_evaltype": "0",
            "tags": [
                {
                    "tag": "scope",
                    "operator": "0",
                    "value": "performance"
                }
            ]
        }
    ],
    "id": 1
}
```

[comment]: # ({/75b302a6-3a1b6d17})

[comment]: # ({572555ee-4963c0b1})
### Fonte

CConnector:get() em *ui/include/classes/api/services/CConnector.php*.

[comment]: # ({/572555ee-4963c0b1})
