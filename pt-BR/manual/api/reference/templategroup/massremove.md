[comment]: # ({8b346cf3-f9e8f670})
# templategroup.massremove

[comment]: # ({/8b346cf3-f9e8f670})

[comment]: # ({d7f16b22-b5ff62ed})
### Descrição

`object templategroup.massremove(object parameters)`

Este método permite remover objetos relacionados de vários grupos de templates.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/d7f16b22-b5ff62ed})

[comment]: # ({a3a9bd8d-6102edd8})
### Parâmetros

`(object)` Parâmetros contendo os IDs dos grupos de template a serem atualizados
e os objetos que devem ser removidos.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupids|ID/array|IDs dos [grupos de template](/manual/api/reference/templategroup/object#template-group) a serem atualizados.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|templateids|ID/array|IDs dos [templates](/manual/api/reference/template/object#template) a serem removidos de todos os grupos de template.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/a3a9bd8d-6102edd8})

[comment]: # ({9cf84bdf-2acda80b})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template atualizados na propriedade `groupids`.

[comment]: # ({/9cf84bdf-2acda80b})

[comment]: # ({b41637d2-6044f589})
### Exemplos

[comment]: # ({/b41637d2-6044f589})

[comment]: # ({1a32b2fe-2f48a174})
#### Removendo templates de grupos de templates

Remove dois templates dos grupos de templates fornecidos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.massremove",
    "params": {
        "groupids": [
            "5",
            "6"
        ],
        "templateids": [
            "30050",
            "30001"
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
            "5",
            "6"
        ]
    },
    "id": 1
}
```

[comment]: # ({/1a32b2fe-2f48a174})

[comment]: # ({cb632db0-1d275edf})
### Fonte

CTemplateGroup::massRemove() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/cb632db0-1d275edf})
