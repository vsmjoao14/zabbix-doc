[comment]: # ({95e2f203-05e9a4a1})
# module.update

[comment]: # ({/95e2f203-05e9a4a1})

[comment]: # ({c3aa435b-779d6c90})
### Descrição

`object module.update(object/array modules)`

Este método permite atualizar módulos existentes.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c3aa435b-779d6c90})

[comment]: # ({e10bed16-ad356045})
### Parâmetros

`(object/array)` Propriedades do módulo a serem atualizadas.

A propriedade `moduleid` deve ser definida para cada módulo, todas as outras propriedades são opcionais.
Apenas as propriedades especificadas serão atualizadas.

O método aceita módulos com as [propriedades padrão do módulo](object#module).

[comment]: # ({/e10bed16-ad356045})

[comment]: # ({a32b2d36-cc12ced5})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos módulos atualizados na propriedade `moduleids`.

[comment]: # ({/a32b2d36-cc12ced5})

[comment]: # ({b41637d2-161c7484})
### Exemplos

[comment]: # ({/b41637d2-161c7484})

[comment]: # ({4f50afb8-ee634823})
#### Desabilitando um módulo

Desabilite o módulo "25".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "module.update",
    "params": {
        "moduleid": "25",
        "status": 0
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "moduleids": [
            "25"
        ]
    },
    "id": 1
}
```

[comment]: # ({/4f50afb8-ee634823})

[comment]: # ({30745fe9-28606e62})
### Veja também

-   [Módulo](object#module)
-   [Módulos do frontend](/manual/extensions/frontendmodules)

[comment]: # ({/30745fe9-28606e62})

[comment]: # ({b1f70e97-9dc6573c})
### Fonte

CModule::update() em *ui/include/classes/api/services/CModule.php*.

[comment]: # ({/b1f70e97-9dc6573c})
