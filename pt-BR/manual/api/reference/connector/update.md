[comment]: # ({0ba948d5-0f96d4e3})
# Método connector.update

[comment]: # ({/0ba948d5-0f96d4e3})

[comment]: # ({d595df91-c5c262c6})
### Descrição

`object connector.update(object/array connectors)`

This method allows to update existing connectors.

:::Nota
Este método só é disponível para usuários do tipo *Super admin*. Permissões para chamar o método podem ser revogadas na configurações de role do usuário. Consulte [User roles] (/manual/web_interface/frontend_sections/users/user_roles) for more information.

[comment]: # ({/d595df91-c5c262c6})

[comment]: # ({227630cd-7604a8a7})
### Parâmetros

`(object/array)` Propriedades do conector a serem atualizadas.

A propriedade `connectorid` deve ser definida para cada conector, todas as outras propriedades são opcionais.
Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

Além das [propriedades padrão do conector](object#connector), o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tags|array|[Filtro de tag](/manual/api/reference/connector/object#tag-filter) do conector para substituir o filtro de tag atual.|

[comment]: # ({/227630cd-7604a8a7})

[comment]: # ({ce3e1358-aed16236})
### Valores retornados

`(object)` Retorna um objeto contendo os IDs dos conectores atualizados sob a propriedade  `connectorids`.

[comment]: # ({/ce3e1358-aed16236})

[comment]: # ({b41637d2-20154cf3})
### Exemplos

[comment]: # ({/b41637d2-20154cf3})

[comment]: # ({e1aaffff-4bc523df})
#### Alterando o tipo de autenticação HTTP

Altere o tipo de autenticação HTTP para Bearer para o conector com ID "3".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "connector.update",
    "params": {
        "connectorid": 3,
        "authtype": 5,
        "token": "{$DATA_EXPORT_BEARER_TOKEN}"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "connectorids": [
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/e1aaffff-4bc523df})

[comment]: # ({246e1630-c1adf037})
#### Atualização do filtro tag

Alterar o filtro de tag para o conector com ID "5".

[Request](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "connector.update",
    "params": [
        {
            "connectorid": 5,
            "tags_evaltype": 2,
            "tags": [
                {
                    "tag": "service",
                    "operator": 0,
                    "value": "mysqld"
                },
                {
                    "tag": "error",
                    "operator": 12,
                    "value": ""
                }
            ]
        }
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "connectorids": [
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/246e1630-c1adf037})

[comment]: # ({37d671ce-f93b099e})
### Fonte

CConnector::update() in *ui/include/classes/api/services/CConnector.php*.

[comment]: # ({/37d671ce-f93b099e})
