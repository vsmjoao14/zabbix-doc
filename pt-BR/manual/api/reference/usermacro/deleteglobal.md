[comment]: # ({e91a170d-e91a170d})
# usermacro.deleteglobal

[comment]: # ({/e91a170d-e91a170d})

[comment]: # ({36f2370e-f33727ba})
### Descrição

`object usermacro.deleteglobal(array globalMacroIds)`

Este método permite excluir macros globais.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/36f2370e-f33727ba})

[comment]: # ({0a9d3dbc-0a9d3dbc})
### Parâmetros

`(array)` IDs das macros globais a serem excluídas.

[comment]: # ({/0a9d3dbc-0a9d3dbc})

[comment]: # ({30415b7d-30415b7d})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das macros globais excluídas na propriedade `globalmacroids`.

[comment]: # ({/30415b7d-30415b7d})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({a07f69e4-b377e629})
#### Excluindo múltiplas macros globais

Exclua duas macros globais.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.deleteglobal",
    "params": [
        "32",
        "11"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "globalmacroids": [
            "32",
            "11"
        ]
    },
    "id": 1
}
```

[comment]: # ({/a07f69e4-b377e629})

[comment]: # ({331322ff-331322ff})
### Fonte

CUserMacro::deleteGlobal() in
*ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/331322ff-331322ff})
