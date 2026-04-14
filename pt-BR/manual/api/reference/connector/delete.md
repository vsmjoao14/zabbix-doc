[comment]: # ({df57832b-77549553})
# connector.delete

[comment]: # ({/df57832b-77549553})

[comment]: # ({9c33a1aa-1e18cf5c})
### Descrição

`object connector.delete(array connectorids)`

Este método permite excluir entradas de conectores.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Veja [Funções de Usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/9c33a1aa-1e18cf5c})

[comment]: # ({e1a8f125-55d11efd})
### Parâmetros

`(array)` IDs dos conectores a serem excluídos.

[comment]: # ({/e1a8f125-55d11efd})

[comment]: # ({408723b2-5f42b70a})
### Valores de Retorno

`(object)` Retorna um objeto contendo os IDs dos conectores excluídos na propriedade `connectorids`.

[comment]: # ({/408723b2-5f42b70a})

[comment]: # ({b41637d2-931b87dc})
### Exemplos

[comment]: # ({/b41637d2-931b87dc})

[comment]: # ({5c6de4f1-d07c0442})
#### Excluindo múltiplos conectores

Exclua duas entradas de conector.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "connector.delete",
    "params": [
        3,
        5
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
            "3",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/5c6de4f1-d07c0442})

[comment]: # ({a6fcafd0-b3ee848b})
### Fonte

CConnector::delete() em *ui/include/classes/api/services/CConnector.php*.

[comment]: # ({/a6fcafd0-b3ee848b})
