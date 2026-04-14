[comment]: # ({733de228-82b6f6ff})
# user.provision

[comment]: # ({/733de228-82b6f6ff})

[comment]: # ({bec34a7c-a78ac238})
### Descrição

`object user.provision(object/array users)`

Este método permite provisionar usuários LDAP.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/bec34a7c-a78ac238})

[comment]: # ({c0aab0b4-d03ad838})
### Parâmetros

`(array)` IDs dos usuários a serem provisionados.

[comment]: # ({/c0aab0b4-d03ad838})

[comment]: # ({bcb326f0-26affb31})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos usuários provisionados na propriedade `userids`.

[comment]: # ({/bcb326f0-26affb31})

[comment]: # ({b41637d2-b507f273})
### Exemplos

[comment]: # ({/b41637d2-b507f273})

[comment]: # ({5b6b0473-aef28656})
#### Provisionando múltiplos usuários

Provisionar dois usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.provision",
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

[comment]: # ({/5b6b0473-aef28656})

[comment]: # ({287ccec1-ab3a6b91})
### Fonte

CUser::provision() em *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/287ccec1-ab3a6b91})
