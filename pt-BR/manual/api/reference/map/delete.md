[comment]: # ({bc1a928b-bc1a928b})
# map.delete

[comment]: # ({/bc1a928b-bc1a928b})

[comment]: # ({c7f8fca3-24398e69})
### Descrição

`object map.delete(array mapIds)`

Este método permite excluir mapas.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c7f8fca3-24398e69})

[comment]: # ({57a8b77a-57a8b77a})
### Parâmetros

`(array)` IDs dos mapas a serem excluídos.

[comment]: # ({/57a8b77a-57a8b77a})

[comment]: # ({f04e039f-f04e039f})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos mapas excluídos na propriedade `sysmapids.

[comment]: # ({/f04e039f-f04e039f})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4cd159b0-87539545})
#### Excluir vários mapas

Exclua dois mapas.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "map.delete",
    "params": [
        "12",
        "34"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "sysmapids": [
            "12",
            "34"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4cd159b0-87539545})

[comment]: # ({4880bc2b-4880bc2b})
### Fonte

CMap::delete() in *ui/include/classes/api/services/CMap.php*.

[comment]: # ({/4880bc2b-4880bc2b})
