[comment]: # ({8e295f21-f9e8f670})
# templategroup.massadd

[comment]: # ({/8e295f21-f9e8f670})

[comment]: # ({4eebb3e3-b5ff62ed})
### Descrição

`object templategroup.massadd(object parameters)`

Este método permite adicionar simultaneamente vários objetos relacionados a todos os grupos de templates fornecidos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/4eebb3e3-b5ff62ed})

[comment]: # ({49b88fb8-3ff1a765})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos grupos de templates a serem atualizados
e os objetos a serem adicionados a todos os grupos de templates.

O método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de templates](/manual/api/reference/templategroup/object#template-group) a serem atualizados.<br><br>Os grupos de templates devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|templates|object/array|[Templates](/manual/api/reference/template/object#template) a serem adicionados a todos os grupos de templates.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/49b88fb8-3ff1a765})

[comment]: # ({9cf84bdf-cc7938a3})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template atualizados na propriedade `groupids`.

[comment]: # ({/9cf84bdf-cc7938a3})

[comment]: # ({b41637d2-518dc5ee})
### Exemplos

[comment]: # ({/b41637d2-518dc5ee})

[comment]: # ({d6d75ca0-3954c00e})
#### Adicionando templates a grupos de templates

Adicione dois templates a grupos de templates com IDs 12 e 13.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.massadd",
    "params": {
        "groups": [
            {
                "groupid": "12"
            },
            {
                "groupid": "13"
            }
        ],
        "templates": [
            {
                "templateid": "10486"
            },
            {
                "templateid": "10487"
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
            "12",
            "13"
        ]
    },
    "id": 1
}
```

[comment]: # ({/d6d75ca0-3954c00e})

[comment]: # ({f3cd9368-d05fe284})
### Veja também

-   [Template](/manual/api/reference/template/object#template)

[comment]: # ({/f3cd9368-d05fe284})

[comment]: # ({afff73ad-47263542})
### Fonte

CTemplateGroup::massAdd() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/afff73ad-47263542})
