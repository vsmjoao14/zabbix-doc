[comment]: # ({9dee678d-9dee678d})
# templatedashboard.delete

[comment]: # ({/9dee678d-9dee678d})

[comment]: # ({9a7f7f58-f76c3800})
### Descrição

`object templatedashboard.delete(array templateDashboardIds)`

Este método permite excluir dashboards de template.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/9a7f7f58-f76c3800})

[comment]: # ({276bf1c0-276bf1c0})
### Parâmetros

`(array)` IDs de templates de dashboard para deletar.

[comment]: # ({/276bf1c0-276bf1c0})

[comment]: # ({73b9628f-73b9628f})
### Retorno de valores

`(object)` Retorna um objeto contendo os IDs dos templates de dashboards deletados na propriedade
`dashboardids`.

[comment]: # ({/73b9628f-73b9628f})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({d5d697e7-5c967ef8})
#### Excluindo vários painéis de template

Exclua dois painéis de template.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templatedashboard.delete",
    "params": [
        "45",
        "46"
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
            "45",
            "46"
        ]
    },
    "id": 1
}
```

[comment]: # ({/d5d697e7-5c967ef8})

[comment]: # ({d4de7a93-d4de7a93})
### Fonte

CTemplateDashboard::delete() in
*ui/include/classes/api/services/CTemplateDashboard.php*.

[comment]: # ({/d4de7a93-d4de7a93})
