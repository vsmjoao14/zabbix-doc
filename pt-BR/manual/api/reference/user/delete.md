[comment]: # ({bab9094f-bab9094f})
# user.delete

[comment]: # ({/bab9094f-bab9094f})

[comment]: # ({c62404c3-1f1b6511})
### Descrição

`object user.delete(array users)`

Este método permite excluir usuários.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/c62404c3-1f1b6511})

[comment]: # ({213fafcd-213fafcd})
### Parâmetros

`(array)` IDs de usuários a serem excluídos.

[comment]: # ({/213fafcd-213fafcd})

[comment]: # ({17d395f4-17d395f4})
### Valores de retorno  
  
`(object)` Retorna um objeto contendo os IDs dos usuários excluídos na propriedade `userids`.

[comment]: # ({/17d395f4-17d395f4})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({8da6abf8-783cb2af})
#### Excluindo vários usuários

Exclua dois usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.delete",
    "params": [
        "1",
        "5"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userids": [
            "1",
            "5"
        ]
    },
    "id": 1
}
```

[comment]: # ({/8da6abf8-783cb2af})

[comment]: # ({8c5510d6-8c5510d6})
### Fonte

CUser::delete() in *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/8c5510d6-8c5510d6})
