[comment]: # ({0a247a7d-0a247a7d})
# graphprototype.delete

[comment]: # ({/0a247a7d-0a247a7d})

[comment]: # ({6433bb0c-8256b270})
### Descrição

`object graphprototype.delete(array graphPrototypeIds)`

Este método permite excluir protótipos de gráficos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/6433bb0c-8256b270})

[comment]: # ({3e4a53cc-3e4a53cc})
### Parâmetros

`(array)` IDs dos protótipos de gráfico a serem excluídos.

[comment]: # ({/3e4a53cc-3e4a53cc})

[comment]: # ({82123f70-82123f70})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do gráfico excluído
protótipos sob a propriedade `graphids`.

[comment]: # ({/82123f70-82123f70})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({ce5f8001-d24b4f06})
#### Excluindo múltiplos protótipos de gráficos

Exclua dois protótipos de gráficos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graphprototype.delete",
    "params": [
        "652",
        "653"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "graphids": [
            "652",
            "653"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ce5f8001-d24b4f06})

[comment]: # ({21f88b2f-21f88b2f})
### Fonte

CGraphPrototype::delete() in
*ui/include/classes/api/services/CGraphPrototype.php*.

[comment]: # ({/21f88b2f-21f88b2f})
