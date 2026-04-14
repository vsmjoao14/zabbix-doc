[comment]: # ({a16741b3-a16741b3})
# usermacro.updateglobal

[comment]: # ({/a16741b3-a16741b3})

[comment]: # ({9d774d8a-19b16b0b})
### Descrição

`object usermacro.updateglobal(object/array globalMacros)`

Este método permite atualizar macros globais existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja
[Funções de
usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/9d774d8a-19b16b0b})

[comment]: # ({86801382-be7c969e})
### Parâmetros

`(object/array)` [Propriedades de macro global](object#global-macro) a serem
atualizadas.

A propriedade `globalmacroid` deve ser definida para cada macro global, todas
as outras propriedades são opcionais. Somente as propriedades passadas serão
atualizadas, todas as outras permanecerão inalteradas.

[comment]: # ({/86801382-be7c969e})

[comment]: # ({9c6d43ad-9c6d43ad})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs das macros globais atualizadas na propriedade `globalmacroids`.

[comment]: # ({/9c6d43ad-9c6d43ad})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({4df50124-bd208b05})
#### Alterando o valor de uma macro global

Altere o valor de uma macro global para "public".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "usermacro.updateglobal",
    "params": {
        "globalmacroid": "1",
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
        "globalmacroids": [
            "1"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4df50124-bd208b05})

[comment]: # ({85ca09bc-85ca09bc})
### Fonte

CUserMacro::updateGlobal() in
*ui/include/classes/api/services/CUserMacro.php*.

[comment]: # ({/85ca09bc-85ca09bc})
