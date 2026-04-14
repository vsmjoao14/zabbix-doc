[comment]: # ({acca5f57-acca5f57})
# settings.update

[comment]: # ({/acca5f57-acca5f57})

[comment]: # ({6375071d-9252b567})
### Descrição

`object settings.update(object settings)`

Este método permite atualizar as configurações comuns existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja
[Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/6375071d-9252b567})

[comment]: # ({0782d4ac-7e621fea})
### Parâmetros

`(object)` [Propriedades de configurações](object#settings) a serem atualizadas.

[comment]: # ({/0782d4ac-7e621fea})

[comment]: # ({f63e579c-440363c6})
### Valores de retorno

`(array)` Retorna um array com os nomes dos parâmetros atualizados.

[comment]: # ({/f63e579c-440363c6})

[comment]: # ({475c98ad-c59f767c})
### Exemplos

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "settings.update",
    "params": {
        "login_attempts": "1",
        "login_block": "1m"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        "login_attempts",
        "login_block"
    ],
    "id": 1
}
```

[comment]: # ({/475c98ad-c59f767c})

[comment]: # ({e23f9161-e23f9161})
### Fonte

CSettings::update() in *ui/include/classes/api/services/CSettings.php*.

[comment]: # ({/e23f9161-e23f9161})
