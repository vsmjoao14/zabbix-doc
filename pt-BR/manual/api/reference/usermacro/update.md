[comment]: # ({2ed6e81f-2ed6e81f})
# usermacro.update

[comment]: # ({/2ed6e81f-2ed6e81f})

[comment]: # ({418ab7e0-23e3a148})
### Descrição

`object usermacro.update(object/array hostMacros)`

Este método permite atualizar macros de host existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/418ab7e0-23e3a148})

[comment]: # ({495251b4-f8ce947c})
### Parâmetros

`(object/array)` [Propriedades de macro de host](object#host-macro) a serem
atualizadas.

A propriedade `hostmacroid` deve ser definida para cada macro de host, todas
as outras propriedades são opcionais. Apenas as propriedades passadas serão
atualizadas, todas as outras permanecerão inalteradas.

[comment]: # ({/495251b4-f8ce947c})

[comment]: # ({5e19fc38-5e19fc38})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das macros de host atualizadas na propriedade `hostmacroids`.

[comment]: # ({/5e19fc38-5e19fc38})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({985ee438-bc8ce678})
#### Alterando o valor de uma macro de host

Altere o valor de uma macro de host para "public".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.update",
    "params": {
        "hostmacroid": "1",
        "value": "public"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostmacroids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/985ee438-bc8ce678})

[comment]: # ({6948283e-129f453e})
#### Alterar o valor da macro que foi criada por regra de descoberta

Converta a macro "automática" criada pela regra de descoberta para "manual" e altere seu valor para "novo-valor".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.update",
    "params": {
        "hostmacroid": "1",
        "value": "novo-valor",
        "automatic": "0"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostmacroids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/6948283e-129f453e})

[comment]: # ({2eddd7d2-2eddd7d2})
### Fonte

CUserMacro::update() in
*ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/2eddd7d2-2eddd7d2})
