[comment]: # ({8790eaaa-8790eaaa})
# user.unblock

[comment]: # ({/8790eaaa-8790eaaa})

[comment]: # ({60286833-ae802b92})
### Descrição

`object user.unblock(array userids)`

Este método permite desbloquear usuários.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/60286833-ae802b92})

[comment]: # ({cdc313c2-cdc313c2})
### Parâmetros

`(array)` IDs dos usuários a serem desbloqueados.

[comment]: # ({/cdc313c2-cdc313c2})

[comment]: # ({751d77e0-751d77e0})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos usuários desbloqueados
na propriedade `userids`.

[comment]: # ({/751d77e0-751d77e0})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({40ffcaf8-2d447a22})
#### Desbloqueando vários usuários

Desbloqueie dois usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.unblock",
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

[comment]: # ({/40ffcaf8-2d447a22})

[comment]: # ({e10b30be-e10b30be})
### Fonte

CUser::unblock() in *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/e10b30be-e10b30be})
