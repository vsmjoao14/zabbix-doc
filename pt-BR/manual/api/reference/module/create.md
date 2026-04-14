[comment]: # ({33a6b22e-2f868b63})
# module.create

[comment]: # ({/33a6b22e-2f868b63})

[comment]: # ({da5198e9-b100d64b})
### Descrição

`object module.create(object/array modules)`

Este método permite instalar novos módulos de frontend.

::: noteclassic
Este método está disponível apenas para o tipo de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

::: noteimportant
Os arquivos do módulo devem ser descompactados manualmente nos subdiretórios corretos, correspondendo à propriedade `relative_path` dos módulos.
:::

[comment]: # ({/da5198e9-b100d64b})

[comment]: # ({b5fc0458-a3899c85})
### Parâmetros

`(object/array)` Módulos a serem criados.

O método aceita módulos com as [propriedades padrão do módulo](object#module).

[comment]: # ({/b5fc0458-a3899c85})

[comment]: # ({ecf1e93b-b4af5197})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos módulos instalados na propriedade `moduleids`.
A ordem dos IDs retornados corresponde à ordem dos módulos passados.

[comment]: # ({/ecf1e93b-b4af5197})

[comment]: # ({b41637d2-d5892b27})
### Exemplos

[comment]: # ({/b41637d2-d5892b27})

[comment]: # ({78517ea1-f4bbc4e4})
#### Instalando um módulo

Instale um módulo com o status "Ativado".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "module.create",
    "params": {
        "id": "example_module",
        "relative_path": "modules/example_module",
        "status": 1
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

[comment]: # ({/78517ea1-f4bbc4e4})

[comment]: # ({30745fe9-97287e12})
### Veja também

-   [Módulo](object#module)
-   [Módulos do frontend](/manual/extensions/frontendmodules)

[comment]: # ({/30745fe9-97287e12})

[comment]: # ({c96370ba-174be480})
### Fonte

CModule::create() em *ui/include/classes/api/services/CModule.php*.

[comment]: # ({/c96370ba-174be480})
