[comment]: # ({7cbac97f-7cbac97f})
# report.delete

[comment]: # ({/7cbac97f-7cbac97f})

[comment]: # ({acb60529-c6ffcbad})
### Descrição

`object report.delete(array reportids)`

Este método permite excluir relatórios agendados.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/acb60529-c6ffcbad})

[comment]: # ({d8777019-d8777019})
### Parâmetros

`(array)` IDs dos relatórios programados a serem excluídos.

[comment]: # ({/d8777019-d8777019})

[comment]: # ({ee60543b-ee60543b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos relatórios programados excluídos na propriedade `reportids`.

[comment]: # ({/ee60543b-ee60543b})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({1a799b75-71c35868})
#### Excluindo vários relatórios agendados

Exclua dois relatórios agendados.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "report.delete",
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
        "reportids": [
            "1",
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/1a799b75-71c35868})

[comment]: # ({3c3c511e-3c3c511e})
### Fonte

CReport::delete() in *ui/include/classes/api/services/CReport.php*.

[comment]: # ({/3c3c511e-3c3c511e})
