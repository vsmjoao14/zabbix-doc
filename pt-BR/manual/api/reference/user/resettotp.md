[comment]: # ({9773f653-4af7a213})
# user.resettotp

[comment]: # ({/9773f653-4af7a213})

[comment]: # ({2f760ecf-1d5cf984})
### Descrição

`object user.resettotp(object/array users)`

Este método permite redefinir os segredos TOTP do usuário.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/2f760ecf-1d5cf984})

[comment]: # ({c8b7ac78-eed4792f})
### Parâmetros

`(array)` IDs dos usuários para os quais redefinir os segredos TOTP.

::: noteclassic
As sessões de usuário para os usuários especificados também serão excluídas (exceto para o usuário que está enviando a solicitação).
:::

[comment]: # ({/c8b7ac78-eed4792f})

[comment]: # ({261f8ac9-664dd395})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos usuários para os quais os segredos TOTP foram redefinidos, sob a propriedade `userids`.

[comment]: # ({/261f8ac9-664dd395})

[comment]: # ({b41637d2-40f7edfd})
### Exemplos

[comment]: # ({/b41637d2-40f7edfd})

[comment]: # ({f5ef228d-9fb090fd})
#### Redefinindo segredos TOTP para vários usuários

Redefina os segredos TOTP para dois usuários.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.resettotp",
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

[comment]: # ({/f5ef228d-9fb090fd})

[comment]: # ({5bd16955-0c80b38e})
### Veja também

-   [Objeto MFA](/manual/api/reference/mfa/object)

[comment]: # ({/5bd16955-0c80b38e})

[comment]: # ({646dbdd5-5ddc468d})
### Fonte

CUser::resettotp() em *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/646dbdd5-5ddc468d})
