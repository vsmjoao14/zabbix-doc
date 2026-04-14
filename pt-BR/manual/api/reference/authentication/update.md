[comment]: # translation:outdated

[comment]: # ({35521717-35521717})
# authentication.update

[comment]: # ({/35521717-35521717})

[comment]: # ({19c357e4-4244aae4})
### Descrição

`object authentication.update(object authentication)`
Este método permite atualizar as configurações de autenticação existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Ver
[User roles](/manual/web_interface/frontend_sections/users/user_roles) para maiores informações.
:::

[comment]: # ({/19c357e4-4244aae4})

[comment]: # ({105c772c-6894664c})
### Parâmetros

`(object)` [Authentication properties](object#authentication) a serem atualizados.

[comment]: # ({/105c772c-6894664c})

[comment]: # ({f63e579c-440363c6})
### Valores de retorno

`(array)` Retorna o array com os nomes dos parâmetros atualizados.

[comment]: # ({/f63e579c-440363c6})

[comment]: # ({8072648f-f95d3166})
### Exemplos

[Request](/manual/api#performing-requests):
```json
{
    "jsonrpc": "2.0",
    "method": "authentication.update",
    "params": {
        "http_auth_enabled": 1,
        "http_case_sensitive": 0,
        "http_login_form": 1
    },
    "auth": "038e1d7b1735c6a5436ee9eae095879e",
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        "http_auth_enabled",
        "http_case_sensitive",
        "http_login_form"
    ],
    "id": 1
}
```

[comment]: # ({/8072648f-f95d3166})

[comment]: # ({97fcecb8-8e7357d5})
### Fonte

CAuthentication::update() em *ui/include/classes/api/services/CAuthentication.php*.

[comment]: # ({/97fcecb8-8e7357d5})
