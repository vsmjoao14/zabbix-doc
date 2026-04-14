[comment]: # ({c233abea-c233abea})
# triggerprototype.delete

[comment]: # ({/c233abea-c233abea})

[comment]: # ({41f71699-4ed080b7})
### Descrição

`object triggerprototype.delete(array triggerPrototypeIds)`

Este método permite excluir protótipos de trigger.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/41f71699-4ed080b7})

[comment]: # ({93be9503-93be9503})
### Parâmetros

`(array)` IDs dos protótipos de trigger a serem excluídos.

[comment]: # ({/93be9503-93be9503})

[comment]: # ({91b09722-91b09722})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos protótipos de trigger excluídos na propriedade `triggerids`.

[comment]: # ({/91b09722-91b09722})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({bb7f3152-ed4ab6a8})
#### Excluindo múltiplos protótipos de trigger

Exclua dois protótipos de trigger.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "triggerprototype.delete",
    "params": [
        "12002",
        "12003"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "triggerids": [
            "12002",
            "12003"
        ]
    },
    "id": 1
}
```

[comment]: # ({/bb7f3152-ed4ab6a8})

[comment]: # ({c4ac1758-c4ac1758})
### Fonte

CTriggerPrototype::delete() in
*ui/include/classes/api/services/CTriggerPrototype.php*.

[comment]: # ({/c4ac1758-c4ac1758})
