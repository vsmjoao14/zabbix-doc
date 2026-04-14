[comment]: # ({a1e429c6-a1e429c6})
# valuemap.delete

[comment]: # ({/a1e429c6-a1e429c6})

[comment]: # ({a8cd22a2-b73af783})
### Descrição

`object valuemap.delete(array valuemapids)`

Este método permite excluir mapas de valores.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/a8cd22a2-b73af783})

[comment]: # ({db6b3809-db6b3809})
### Parâmetros

`(array)` IDs dos valores de mapa a serem deletados.

[comment]: # ({/db6b3809-db6b3809})

[comment]: # ({59feda24-59feda24})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos mapas de valores excluídos na propriedade `valuemapids`.

[comment]: # ({/59feda24-59feda24})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({66cfb77c-bf1c93a7})
#### Excluindo vários mapas de valores

Exclua dois mapas de valores.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "valuemap.delete",
    "params": [
        "1",
        "2"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "valuemapids": [
            "1",
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/66cfb77c-bf1c93a7})

[comment]: # ({908d048e-908d048e})
### Fonte

CValueMap::delete() in *ui/include/classes/api/services/CValueMap.php*.

[comment]: # ({/908d048e-908d048e})
