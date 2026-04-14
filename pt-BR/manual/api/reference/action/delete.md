[comment]: # ({3d0c523c-3d0c523c})
# ação.excluir

[comment]: # ({/3d0c523c-3d0c523c})

[comment]: # ({fd1336f0-c056f978})
### Descrição

`object action.delete(array actionIds)`

Este método permite excluir ações.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/fd1336f0-c056f978})

[comment]: # ({f66aff82-f66aff82})
### Parâmetros

`(array)` IDs das ações a serem excluídas.

[comment]: # ({/f66aff82-f66aff82})

[comment]: # ({04c6deae-04c6deae})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das ações excluídas
sob a propriedade `actionids`.

[comment]: # ({/04c6deae-04c6deae})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({b1f7d266-36abb590})
#### Excluir várias ações

Excluir duas ações.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "action.delete",
    "params": [
        "17",
        "18"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "actionids": [
            "17",
            "18"
        ]
    },
    "id": 1
}
```

[comment]: # ({/b1f7d266-36abb590})

[comment]: # ({70602a31-70602a31})
### Fonte

CAction::delete() in *ui/include/classes/api/services/CAction.php*.

[comment]: # ({/70602a31-70602a31})
