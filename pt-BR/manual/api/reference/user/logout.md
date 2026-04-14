[comment]: # ({860084e0-860084e0})
# user.logout

[comment]: # ({/860084e0-860084e0})

[comment]: # ({6bb0ca9b-d6ff52eb})
### Descrição

`string/object user.logout(array)`

Este método permite sair da API e invalida o token de autenticação atual.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/6bb0ca9b-d6ff52eb})

[comment]: # ({4fa8a419-4fa8a419})
### Parâmetros

`(array)` O método aceita um array vazio.

[comment]: # ({/4fa8a419-4fa8a419})

[comment]: # ({66018290-66018290})
### Valores de retorno
  
`(boolean)` Retorna `true` se o usuário foi desconectado com sucesso.

[comment]: # ({/66018290-66018290})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({1d5720be-b5326b2b})
#### Logout

Faz logout da API.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "user.logout",
    "params": [],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": true,
    "id": 1
}
```

[comment]: # ({/1d5720be-b5326b2b})

[comment]: # ({02f79c40-02f79c40})
### Veja também

-   [user.login](login)

[comment]: # ({/02f79c40-02f79c40})

[comment]: # ({7fd9f53c-7fd9f53c})
### Fonte

CUser::login() in *ui/include/classes/api/services/CUser.php*.

[comment]: # ({/7fd9f53c-7fd9f53c})
