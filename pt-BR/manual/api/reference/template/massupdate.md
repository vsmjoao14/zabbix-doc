[comment]: # ({e42e8a0a-e42e8a0a})
# template.massupdate

[comment]: # ({/e42e8a0a-e42e8a0a})

[comment]: # ({07d18cd5-cf27d8f8})
### Descrição

`object template.massupdate(object parameters)`

Este método permite substituir ou remover simultaneamente objetos relacionados
e atualizar propriedades em vários templates.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função de usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/07d18cd5-cf27d8f8})

[comment]: # ({36905fa8-1f7d5759})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos templates a serem atualizados e os objetos a serem substituídos nos templates.

O método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|templates|object/array|[Templates](/manual/api/reference/template/object) a serem atualizados.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|groups|object/array|[Grupos de template](/manual/api/reference/templategroup/object) para substituir os grupos de template atuais aos quais os templates pertencem.<br><br>Os grupos de template devem ter apenas a propriedade `groupid` definida.|
|macros|object/array|[Macros de usuário](/manual/api/reference/usermacro/object) para substituir todas as macros de usuário atuais nos templates fornecidos.|
|templates\_clear|object/array|[Templates](/manual/api/reference/template/object) para desvincular e limpar dos templates fornecidos.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|
|templates\_link|object/array|[Templates](/manual/api/reference/template/object) para substituir os templates atualmente vinculados.<br><br>Os templates devem ter apenas a propriedade `templateid` definida.|

[comment]: # ({/36905fa8-1f7d5759})

[comment]: # ({dcba01c8-dcba01c8})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos modelos atualizados
na propriedade `templateids`.

[comment]: # ({/dcba01c8-dcba01c8})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({089f8542-d18b091c})
#### Desvinculando um template

Desvincule e limpe o template "10091" dos templates fornecidos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.massupdate",
    "params": {
        "templates": [
            {
                "templateid": "10085"
            },
            {
                "templateid": "10086"
            }
        ],
        "templates_clear": [
            {
                "templateid": "10091"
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

[comment]: # ({/089f8542-d18b091c})

[comment]: # ({eec18141-0ecefb75})
#### Substituindo macros de usuário

Substitua todas as macros de usuário pela macro de usuário fornecida em vários templates.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "template.massupdate",
    "params": {
        "templates": [
            {
                "templateid": "10074"
            },
            {
                "templateid": "10075"
            },
            {
                "templateid": "10076"
            },
            {
                "templateid": "10077"
            }
        ],
        "macros": [
            {
                "macro": "{$AGENT.TIMEOUT}",
                "value": "5m",
                "description": "Timeout após o qual o agent é considerado indisponível. Funciona apenas para agents acessíveis a partir do Zabbix server/proxy (modo passivo)."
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
            "10074",
            "10075",
            "10076",
            "10077"
        ]
    },
    "id": 1
}
```

[comment]: # ({/eec18141-0ecefb75})

[comment]: # ({6b25b639-5d283e35})
### Veja também

-   [template.update](update)
-   [template.massadd](massadd)
-   [Grupo de template](/manual/api/reference/templategroup/object#template-group)
-   [Macro de usuário](/manual/api/reference/usermacro/object#hosttemplate-level-macro)

[comment]: # ({/6b25b639-5d283e35})

[comment]: # ({b5f8dcd9-b5f8dcd9})
### Fonte

CTemplate::massUpdate() in
*ui/include/classes/api/services/CTemplate.php*.

[comment]: # ({/b5f8dcd9-b5f8dcd9})
