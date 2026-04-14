[comment]: # ({53fcebe8-67173444})
# module.delete

[comment]: # ({/53fcebe8-67173444})

[comment]: # ({4f4c717d-d77031eb})
### Descrição

`object module.delete(array moduleids)`

Este método permite desinstalar módulos.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

::: noteimportant
Os arquivos do módulo devem ser removidos manualmente.
:::

[comment]: # ({/4f4c717d-d77031eb})

[comment]: # ({ccf2e7b0-80000d5f})
### Parâmetros

`(array)` IDs dos módulos a serem desinstalados.

[comment]: # ({/ccf2e7b0-80000d5f})

[comment]: # ({f0b773b5-aa920f60})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos módulos desinstalados na propriedade `moduleids`.

[comment]: # ({/f0b773b5-aa920f60})

[comment]: # ({b41637d2-74412f73})
### Exemplos

[comment]: # ({/b41637d2-74412f73})

[comment]: # ({2ba2e58d-ff2a05e3})
#### Desinstalando múltiplos módulos

Desinstale os módulos "27" e "28".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "module.delete",
    "params": [
        "27",
        "28"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "moduleids": [
            "27",
            "28"
        ]
    },
    "id": 1
}
```

[comment]: # ({/2ba2e58d-ff2a05e3})

[comment]: # ({6774aab4-489a0d8e})
### Fonte

CModule::delete() em *ui/include/classes/api/services/CModule.php*.

[comment]: # ({/6774aab4-489a0d8e})
