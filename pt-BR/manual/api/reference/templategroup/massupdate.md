[comment]: # ({316af8fa-f9e8f670})
# templategroup.massupdate

[comment]: # ({/316af8fa-f9e8f670})

[comment]: # ({ba2bf0cc-b5ff62ed})
### Descrição

`object templategroup.massupdate(object parameters)`

Este método permite substituir templates pelos especificados em vários grupos de templates.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/ba2bf0cc-b5ff62ed})

[comment]: # ({5a9efe78-3ff1a765})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos grupos de templates a serem atualizados
e os objetos que devem ser atualizados.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de templates](/manual/api/reference/templategroup/object#template-group) a serem atualizados.<br><br>Os grupos de templates devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|templates|object/array|[Templates](/manual/api/reference/template/object#template) para substituir o template atual nos grupos de templates fornecidos.<br>Todos os outros templates, exceto os mencionados, serão excluídos dos grupos de templates.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/5a9efe78-3ff1a765})

[comment]: # ({9cf84bdf-2acda80b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template atualizados na propriedade `groupids`.

[comment]: # ({/9cf84bdf-2acda80b})

[comment]: # ({b41637d2-6044f589})
### Exemplos

[comment]: # ({/b41637d2-6044f589})

[comment]: # ({c8b27a38-2f48a174})
#### Substituindo templates em um grupo de templates

Substitua todos os templates em um grupo de templates pelos templates mencionados.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.massupdate",
    "params": {
        "groups": [
            {
                "groupid": "8"
            }
        ],
        "templates": [
            {
                "templateid": "40050"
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
        "groupids": [
            "8",
        ]
    },
    "id": 1
}
```

[comment]: # ({/c8b27a38-2f48a174})

[comment]: # ({00455354-b67f136e})
### Veja também

-   [templategroup.update](update)
-   [templategroup.massadd](massadd)
-   [Template](/manual/api/reference/template/object#template)

[comment]: # ({/00455354-b67f136e})

[comment]: # ({052332f3-1d8a51d4})
### Fonte

CTemplateGroup::massUpdate() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/052332f3-1d8a51d4})
