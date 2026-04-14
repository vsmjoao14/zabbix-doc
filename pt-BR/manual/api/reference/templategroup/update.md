[comment]: # ({08ca2ccd-f9e8f670})
# templategroup.update

[comment]: # ({/08ca2ccd-f9e8f670})

[comment]: # ({3ee92a94-b5ff62ed})
### Descrição

`object templategroup.update(object/array templateGroups)`

Este método permite atualizar grupos de templates existentes.

::: noteclassic
Este método está disponível apenas para os tipos de usuário *Admin* e *Super admin*. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/3ee92a94-b5ff62ed})

[comment]: # ({50a042ce-6102edd8})
### Parâmetros

`(object/array)` [Propriedades do grupo de template](object#template-group) a serem
atualizadas.

A propriedade `groupid` deve ser definida para cada grupo de template, todas as outras
propriedades são opcionais. Somente as propriedades fornecidas serão atualizadas, todas
as outras permanecerão inalteradas.

[comment]: # ({/50a042ce-6102edd8})

[comment]: # ({9cf84bdf-1275df2c})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template atualizados na propriedade `groupids`.

[comment]: # ({/9cf84bdf-1275df2c})

[comment]: # ({b41637d2-9341f38c})
### Exemplos

[comment]: # ({/b41637d2-9341f38c})

[comment]: # ({085ee377-8889f8e9})
#### Renomeando um grupo de templates

Renomeie um grupo de templates para "Templates/Databases"

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.update",
    "params": {
        "groupid": "7",
        "name": "Templates/Databases"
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
            "7"
        ]
    },
    "id": 1
}
```

[comment]: # ({/085ee377-8889f8e9})

[comment]: # ({7ae098d5-931c9c76})
### Fonte

CTemplateGroup::update() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/7ae098d5-931c9c76})
