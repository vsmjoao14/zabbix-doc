[comment]: # ({29d349c1-f9e8f670})
# templategroup.delete

[comment]: # ({/29d349c1-f9e8f670})

[comment]: # ({288cc663-b5ff62ed})
### Descrição

`object templategroup.delete(array templateGroupIds)`

Este método permite excluir grupos de templates.

Um grupo de templates não pode ser excluído se contiver templates que pertencem apenas a este grupo.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/288cc663-b5ff62ed})

[comment]: # ({cc11ccac-55384a41})
### Parâmetros

`(array)` IDs dos grupos de template a serem excluídos.

[comment]: # ({/cc11ccac-55384a41})

[comment]: # ({783f539f-d49e0667})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template excluídos na propriedade `groupids`.

[comment]: # ({/783f539f-d49e0667})

[comment]: # ({b41637d2-e8653e4d})
### Exemplos

[comment]: # ({/b41637d2-e8653e4d})

[comment]: # ({461526cf-1aca44e8})
#### Excluindo vários grupos de template

Exclua dois grupos de template.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.delete",
    "params": [
        "107814",
        "107815"
    ],
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": {
        "groupids": [
            "107814",
            "107815"
        ]
    },
    "id": 1
}
```

[comment]: # ({/461526cf-1aca44e8})

[comment]: # ({48ae452a-918ba5f6})
### Fonte

CTemplateGroup::delete() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/48ae452a-918ba5f6})
