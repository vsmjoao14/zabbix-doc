[comment]: # ({8c618db1-8c618db1})
# template.massadd

[comment]: # ({/8c618db1-8c618db1})

[comment]: # ({644f677f-399b9834})
### Descrição

`object template.massadd(object parameters)`

Este método permite adicionar simultaneamente vários objetos relacionados aos templates fornecidos.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/644f677f-399b9834})

[comment]: # ({db47a0fd-4167b841})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos templates a serem atualizados e
os objetos a serem adicionados aos templates.

O método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|templates|object/array|[Templates](/manual/api/reference/template/object) a serem atualizados.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groups|object/array|[Grupos de template](/manual/api/reference/templategroup/object) para adicionar os templates fornecidos.<br><br>Os grupos de template devem ter apenas a propriedade `groupid` definida.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) a serem criadas para os templates fornecidos.|
|templates\_link|object/array|[Templates](/manual/api/reference/template/object) para vincular aos templates fornecidos.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|

[comment]: # ({/db47a0fd-4167b841})

[comment]: # ({dcba01c8-dcba01c8})
### Retorno de valores

`(object)` Retorna um objeto que contenha os IDs dos templates atualizados
na propriedade `templateids`.

[comment]: # ({/dcba01c8-dcba01c8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({9ee15989-f8fe44e4})
#### Vincular um grupo a templates

Adicione o grupo de template "2" a dois templates.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.massadd",
    "params": {
        "templates": [
            {
                "templateid": "10085"
            },
            {
                "templateid": "10086"
            }
        ],
        "groups": [
            {
                "groupid": "2"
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
        "templateids": [
            "10085",
            "10086"
        ]
    },
    "id": 1
}
```

[comment]: # ({/9ee15989-f8fe44e4})

[comment]: # ({87e8784f-7dbed7e5})
#### Vincular dois templates a um template

Vincule os templates "10106" e "10104" ao template "10073".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.massadd",
    "params": {
        "templates": [
            {
                "templateid": "10073"
            }
        ],
        "templates_link": [
            {
                "templateid": "10106"
            },
            {
                "templateid": "10104"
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
        "templateids": [
            "10073"
        ]
    },
    "id": 1
}
```

[comment]: # ({/87e8784f-7dbed7e5})

[comment]: # ({73d79282-bd8dd370})
### Veja também

-   [template.update](update)
-   [Host](/manual/api/reference/host/object#host)
-   [Grupo de template](/manual/api/reference/templategroup/object#template-group)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)

[comment]: # ({/73d79282-bd8dd370})

[comment]: # ({2f7abcb1-2f7abcb1})
### Fonte

CTemplate::massAdd() in *ui/include/classes/api/services/CTemplate.php*.

[comment]: # ({/2f7abcb1-2f7abcb1})
