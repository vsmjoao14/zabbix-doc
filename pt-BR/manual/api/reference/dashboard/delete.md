[comment]: # aside: 3

[comment]: # ({faff6037-faff6037})
# painel.delete

[comment]: # ({/faff6037-faff6037})

[comment]: # ({4d3377fa-6f29484b})
### Descrição

`object dashboard.delete(array dashboardids)`

Este método permite excluir dashboards.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/4d3377fa-6f29484b})

[comment]: # ({4fd471a4-4fd471a4})
### Parâmetros

`(array)` IDs dos painéis a serem excluídos.

[comment]: # ({/4fd471a4-4fd471a4})

[comment]: # ({c04394d8-c04394d8})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do
painéis sob a propriedade `dashboardids`.

[comment]: # ({/c04394d8-c04394d8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({bca9b517-4d5d4a5d})
#### Excluindo vários painéis

Exclua dois painéis.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dashboard.delete",
    "params": [
        "2",
        "3"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "dashboardids": [
            "2",
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/bca9b517-4d5d4a5d})

[comment]: # ({2bc6b04b-2bc6b04b})
### Fonte

CDashboard::delete() in
*ui/include/classes/api/services/CDashboard.php*.

[comment]: # ({/2bc6b04b-2bc6b04b})
