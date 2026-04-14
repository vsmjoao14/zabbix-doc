[comment]: # ({0aafdb81-0aafdb81})
# maintenance.delete

[comment]: # ({/0aafdb81-0aafdb81})

[comment]: # ({e15fc88c-5afbd3a3})
### Descrição

`object maintenance.delete(array maintenanceIds)`

Este método permite excluir períodos de manutenção.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/e15fc88c-5afbd3a3})

[comment]: # ({a218bada-9828d580})
### Parâmetros

`(array)` IDs dos períodos de manutenção a serem excluídos.

[comment]: # ({/a218bada-9828d580})

[comment]: # ({9a613669-1bb5e665})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos períodos de manutenção excluídos na propriedade `maintenanceids`.

[comment]: # ({/9a613669-1bb5e665})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({1045fb6f-9baa4c26})
#### Excluindo múltiplos períodos de manutenção

Exclua dois períodos de manutenção.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "maintenance.delete",
    "params": [
        "3",
        "1"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "maintenanceids": [
            "3",
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/1045fb6f-9baa4c26})

[comment]: # ({87f95129-87f95129})
### Fonte

CMaintenance::delete() in
*ui/include/classes/api/services/CMaintenance.php*.

[comment]: # ({/87f95129-87f95129})
