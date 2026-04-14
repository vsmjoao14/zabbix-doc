[comment]: # ({011dac20-f9e8f670})
# templategroup.propagate

[comment]: # ({/011dac20-f9e8f670})



[comment]: # ({d92be2e3-b5ff62ed})
### Descrição

`object templategroup.propagate(object parameters)`

Este método permite aplicar permissões a todos os subgrupos de grupos de template.

::: noteclassic
Este método está disponível apenas para tipos de usuário *Super admin*.
As permissões para chamar o método podem ser revogadas nas configurações de função do usuário.
Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles)
para mais informações.
:::

[comment]: # ({/d92be2e3-b5ff62ed})



[comment]: # ({cc7f9d5f-6102edd8})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groups|object/array|[Grupos de template](/manual/api/reference/templategroup/object#template-group) a serem propagados.<br><br>Os grupos de template devem ter apenas a propriedade `groupid` definida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|permissions|boolean|Defina como `true` se precisar propagar permissões.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/cc7f9d5f-6102edd8})



[comment]: # ({9ef1e089-fac1a1ce})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs dos grupos de template propagados na propriedade `groupids`.

[comment]: # ({/9ef1e089-fac1a1ce})



[comment]: # ({b41637d2-0ed127f4})
### Exemplos

[comment]: # ({/b41637d2-0ed127f4})



[comment]: # ({66027f30-58284f05})
#### Propagando permissões de grupo de template para seus subgrupos.

Propaga permissões de grupo de template para seus subgrupos.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.propagate",
    "params": {
        "groups": [
            {
                "groupid": "15"
            }
        ],
        "permissions": true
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
            "15",
        ]
    },
    "id": 1
}
```

[comment]: # ({/66027f30-58284f05})



[comment]: # ({00455354-de4769f6})
### Veja também

-   [templategroup.update](update)
-   [templategroup.massadd](massadd)
-   [Template](/manual/api/reference/template/object#template)

[comment]: # ({/00455354-de4769f6})



[comment]: # ({7cdbc801-870c4596})
### Fonte

CTemplateGroup::propagate() em
*ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/7cdbc801-870c4596})
