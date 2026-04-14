[comment]: # ({a79da37c-a79da37c})
# user.create

[comment]: # ({/a79da37c-a79da37c})

[comment]: # ({6269f520-7dc5480b})
### Descrição

`object user.create(object/array users)`

Este método permite criar novos usuários.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

::: noteclassic
A força da senha do usuário é validada de acordo com as regras de política de senha definidas pela API de Autenticação. Veja [API de Autenticação](/manual/api/reference/authentication) para mais informações.
:::

[comment]: # ({/6269f520-7dc5480b})

[comment]: # ({db383808-9e6b7fba})
### Parâmetros

`(object/array)` Usuários a serem criados.

Além das [propriedades padrão do usuário](object#user), o método
aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|usrgrps|array|[Grupos de usuários](/manual/api/reference/usergroup/object#user-group) aos quais o usuário será adicionado.<br><br>Os grupos de usuários devem ter apenas a propriedade `usrgrpid` definida.|
|medias|array|[Mídias do usuário](/manual/api/reference/user/object#media) a serem criadas.|

[comment]: # ({/db383808-9e6b7fba})

[comment]: # ({7e32f5f9-7e32f5f9})
### Valores de retorno
  `(object)` Retorna um objeto contendo os IDs dos usuários criados na propriedade `userids`. A ordem dos IDs retornados corresponde à ordem dos usuários passados.

[comment]: # ({/7e32f5f9-7e32f5f9})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({37809083-0df8c129})
#### Criando um usuário

Crie um novo usuário, adicione-o a um grupo de usuários e crie uma nova mídia para ele.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.create",
    "params": {
        "username": "John",
        "passwd": "Doe123",
        "roleid": "5",
        "usrgrps": [
            {
                "usrgrpid": "7"
            }
        ],
        "medias": [
            {
                "mediatypeid": "1",
                "sendto": [
                    "support@company.com"
                ],
                "active": 0,
                "severity": 63,
                "period": "1-7,00:00-24:00"
            }
        ]
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "userids": [
            "12"
        ]
    },
    "id": 1
}
```

[comment]: # ({/37809083-0df8c129})

[comment]: # ({b839f25d-130699eb})
### Veja também

-   [Autenticação](/manual/api/reference/authentication)
-   [Mídia](/manual/api/reference/user/object#media)
-   [Grupo de usuários](/manual/api/reference/usergroup/object#user-group)
-   [Função](/manual/api/reference/role/object#role)

[comment]: # ({/b839f25d-130699eb})

[comment]: # ({61de33e2-61de33e2})
### Fonte

CUser::create() in *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/61de33e2-61de33e2})
