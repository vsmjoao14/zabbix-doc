[comment]: # ({6b085503-6b085503})
# valuemap.update

[comment]: # ({/6b085503-6b085503})

[comment]: # ({932b4e3f-ab463b0c})
### Descrição

`object valuemap.update(object/array valuemaps)`

Este método permite atualizar mapas de valores existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Consulte
[Funções de
usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/932b4e3f-ab463b0c})

[comment]: # ({fd9eb722-0094db2a})
### Parâmetros

`(object/array)` [Propriedades do mapa de valores](object#value-map) a serem atualizadas.

A propriedade `valuemapid` deve ser definida para cada mapa de valores, todas as outras propriedades são opcionais. Somente as propriedades passadas serão atualizadas, todas as outras permanecerão inalteradas.

[comment]: # ({/fd9eb722-0094db2a})

[comment]: # ({0dbe7e67-0dbe7e67})
### Valores de retorno

`(objeto)` Retorna um objete que contém os IDs de uma atualização de valor
mapeia sob a propriedade `valuemapids`.

[comment]: # ({/0dbe7e67-0dbe7e67})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({ff5e06e9-571fcc62})
#### Alterando o nome do mapa de valores

Altere o nome do mapa de valores para "Device status".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "valuemap.update",
    "params": {
        "valuemapid": "2",
        "name": "Device status"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "valuemapids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ff5e06e9-571fcc62})

[comment]: # ({1b91e008-7b3b6bc4})
#### Alterando mapeamentos para um mapa de valores.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "valuemap.update",
    "params": {
        "valuemapid": "2",
        "mappings": [
            {
                "type": "0",
                "value": "0",
                "newvalue": "Online"
            },
            {
                "type": "0",
                "value": "1",
                "newvalue": "Offline"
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
    "result": {
        "valuemapids": [
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/1b91e008-7b3b6bc4})

[comment]: # ({fc02e5cf-fc02e5cf})
### Fonte

CValueMap::update() in *ui/include/classes/api/services/CValueMap.php*.

[comment]: # ({/fc02e5cf-fc02e5cf})
