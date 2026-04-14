[comment]: # ({edb56cfa-edb56cfa})
# usermacro.delete

[comment]: # ({/edb56cfa-edb56cfa})

[comment]: # ({c54b3aeb-5eb2a780})
### Descrição

`object usermacro.delete(array hostMacroIds)`

Este método permite excluir macros de host.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c54b3aeb-5eb2a780})

[comment]: # ({dd1b319f-dd1b319f})
### Parâmetros

`(array)` IDs das macros de hosts a serem deletadas.

[comment]: # ({/dd1b319f-dd1b319f})

[comment]: # ({cd694080-cd694080})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das macros de host excluídas
na propriedade `hostmacroids`.

[comment]: # ({/cd694080-cd694080})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({ca696482-b2f5bee1})
#### Excluindo várias macros de host

Exclua duas macros de host.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.delete",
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
        "hostmacroids": [
            "32",
            "11"
        ]
    },
    "id": 1
}
```

[comment]: # ({/ca696482-b2f5bee1})

[comment]: # ({9d01c95a-9d01c95a})
### Fonte

CUserMacro::delete() in
*ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/9d01c95a-9d01c95a})
