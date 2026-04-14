[comment]: # ({ae0db7b8-ae0db7b8})
# template.massremove

[comment]: # ({/ae0db7b8-ae0db7b8})

[comment]: # ({6ed93d40-ba911402})
### Descrição

`object template.massremove(object parameters)`

Este método permite remover objetos relacionados de vários templates.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função de usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/6ed93d40-ba911402})

[comment]: # ({42f4c8da-bd7f8b44})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos templates a serem atualizados e os objetos que devem ser removidos.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|templateids|ID/array|IDs dos [templates](/manual/api/reference/template/object#template) a serem atualizados.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groupids|ID/array|IDs dos [grupos de templates](/manual/api/reference/templategroup/object) dos quais remover os templates fornecidos.|
|macros|string/array|IDs das [macros de usuário](/manual/api/reference/usermacro/object) a serem excluídas dos templates fornecidos.|
|templateids\_clear|ID/array|IDs dos [templates](/manual/api/reference/template/object) a serem desvinculados e limpos dos templates fornecidos (upstream).|
|templateids\_link|ID/array|IDs dos [templates](/manual/api/reference/template/object) a serem desvinculados dos templates fornecidos (upstream).|

[comment]: # ({/42f4c8da-bd7f8b44})

[comment]: # ({dcba01c8-dcba01c8})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos modelos atualizados na
propriedade `templateids`.

[comment]: # ({/dcba01c8-dcba01c8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({eb3f1552-20c1ddc2})
#### Removendo templates de um grupo

Remove dois templates do grupo "2".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.massremove",
    "params": {
        "templateids": [
            "10085",
            "10086"
        ],
        "groupids": "2"
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "templateids": [
            "10085",
            "10086"
        ]
    },
    "id": 1
}
```

[comment]: # ({/eb3f1552-20c1ddc2})

[comment]: # ({77ff616d-6459bc33})
#### Desvinculando templates de um host

Desvincule os templates "10106" e "10104" do template "10085".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.massremove",
    "params": {
        "templateids": "10085",
        "templateids_link": [
            "10106",
            "10104"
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
        "templateids": [
            "10085"
        ]
    },
    "id": 1
}
```

[comment]: # ({/77ff616d-6459bc33})

[comment]: # ({4a57fd93-186aec66})
### Veja também

-   [template.update](update)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)

[comment]: # ({/4a57fd93-186aec66})

[comment]: # ({aba9c6f9-aba9c6f9})
### Fonte

CTemplate::massRemove() in
*ui/include/classes/api/services/CTemplate.php*.

[comment]: # ({/aba9c6f9-aba9c6f9})
