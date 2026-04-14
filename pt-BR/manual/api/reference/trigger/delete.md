[comment]: # ({bce5854d-bce5854d})
# trigger.delete

[comment]: # ({/bce5854d-bce5854d})

[comment]: # ({2770f7e5-adb8b388})
### Descrição

`object trigger.delete(array triggerIds)`

Este método permite excluir triggers.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/2770f7e5-adb8b388})

[comment]: # ({fc913e85-fc913e85})
### Parâmetros

`(array)` IDs das trigger a serem excluídas.

[comment]: # ({/fc913e85-fc913e85})

[comment]: # ({a2fb984a-a2fb984a})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs das triggers excluídas na propriedade `triggerids`.

[comment]: # ({/a2fb984a-a2fb984a})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({9186c860-752e2ebb})
#### Excluir múltiplos triggers

Exclua dois triggers.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "trigger.delete",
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

[comment]: # ({/9186c860-752e2ebb})

[comment]: # ({087c0548-087c0548})
### Fonte

CTrigger::delete() in *ui/include/classes/api/services/CTrigger.php*.

[comment]: # ({/087c0548-087c0548})
