[comment]: # ({2a0a5084-2a0a5084})
## host.massremove

[comment]: # ({/2a0a5084-2a0a5084})

[comment]: # ({c46733ea-9c943195})
### Descrição

`object host.massremove(object parameters)`

Este método permite remover objetos relacionados de vários hosts.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/c46733ea-9c943195})

[comment]: # ({7774cf37-689d39a3})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos hosts a serem atualizados e os
objetos que devem ser removidos.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hostids|ID/array|IDs dos hosts a serem atualizados.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groupids|ID/array|IDs dos [grupos de hosts](/manual/api/reference/hostgroup/object) dos quais os hosts fornecidos serão removidos.|
|interfaces|object/array|[Interfaces de host](/manual/api/reference/hostinterface/object) a serem removidas dos hosts fornecidos.<br><br>O objeto de interface de host deve ter apenas as propriedades `ip`, `dns` e `port` definidas.|
|macros|string/array|[Macros de usuário](/manual/api/reference/usermacro/object) a serem excluídas dos hosts fornecidos.|
|templateids|ID/array|IDs dos [templates](/manual/api/reference/template/object) a serem desvinculados dos hosts fornecidos.|
|templateids\_clear|ID/array|IDs dos [templates](/manual/api/reference/template/object) a serem desvinculados e limpos dos hosts fornecidos.|

[comment]: # ({/7774cf37-689d39a3})

[comment]: # ({d166b99b-d166b99b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos hosts atualizados
sob a propriedade `hostids`.

[comment]: # ({/d166b99b-d166b99b})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({e1df8faa-8c635a7b})
#### Desvinculando templates

Desvincule um template de dois hosts e exclua todas as entidades do template.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "host.massremove",
    "params": {
        "hostids": ["69665", "69666"],
        "templateids_clear": "325"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "hostids": [
            "69665",
            "69666"
        ]
    },
    "id": 1
}
```

[comment]: # ({/e1df8faa-8c635a7b})

[comment]: # ({48715467-abd9a8d3})
### Veja também

-   [host.update](update)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)
-   [Interface de host](/manual/api/reference/hostinterface/object#host-interface)

[comment]: # ({/48715467-abd9a8d3})

[comment]: # ({bda21fe6-bda21fe6})
### Fonte

CHost::massRemove() em *ui/include/classes/api/services/CHost.php*.

[comment]: # ({/bda21fe6-bda21fe6})
