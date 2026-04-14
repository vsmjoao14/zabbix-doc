[comment]: # ({c7f20528-f9e8f670})
# templategroup.get

[comment]: # ({/c7f20528-f9e8f670})

[comment]: # ({97635317-b5ff62ed})
### Descrição

`integer/array templategroup.get(object parameters)`

O método permite recuperar grupos de templates de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/97635317-b5ff62ed})

[comment]: # ({6d7dd702-6102edd8})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|graphids|ID/array|Retorna apenas grupos de templates que contenham templates com os gráficos informados.|
|groupids|ID/array|Retorna apenas grupos de templates com os IDs de grupo de template informados.|
|templateids|ID/array|Retorna apenas grupos de templates que contenham os templates informados.|
|triggerids|ID/array|Retorna apenas grupos de templates que contenham templates com os triggers informados.|
|with\_graphs|boolean|Retorna apenas grupos de templates que contenham templates com gráficos.|
|with\_graph\_prototypes|boolean|Retorna apenas grupos de templates que contenham templates com protótipos de gráficos.|
|with\_httptests|boolean|Retorna apenas grupos de templates que contenham templates com verificações web.|
|with\_items|boolean|Retorna apenas grupos de templates que contenham templates com items.<br><br>Sobrescreve os parâmetros `with_simple_graph_items`.|
|with\_item\_prototypes|boolean|Retorna apenas grupos de templates que contenham templates com protótipos de item.<br><br>Sobrescreve o parâmetro `with_simple_graph_item_prototypes`.|
|with\_simple\_graph\_item\_prototypes|boolean|Retorna apenas grupos de templates que contenham templates com protótipos de item, que estejam habilitados para criação e tenham tipo de informação numérica.|
|with\_simple\_graph\_items|boolean|Retorna apenas grupos de templates que contenham templates com items numéricos.|
|with\_templates|boolean|Retorna apenas grupos de templates que contenham templates.|
|with\_triggers|boolean|Retorna apenas grupos de templates que contenham templates com triggers.|
|selectTemplates|query|Retorna uma propriedade [`templates`](/manual/api/reference/template/object) com os templates que pertencem ao grupo de template.<br><br>Suporta `count`.|
|limitSelects|integer|Limita o número de registros retornados por subconsultas.<br><br>Aplica-se às seguintes subconsultas:<br>`selectTemplates` - os resultados serão classificados por `template`.|
|sortfield|string/array|Classifica o resultado pelas propriedades informadas.<br><br>Valores possíveis: `groupid`, `name`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|filter|object|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|

[comment]: # ({/6d7dd702-6102edd8})

[comment]: # ({7223bab1-2bc18eb2})
### Valores de retorno

`(integer/array)` Retorna:

-   um array de objetos;
-   a contagem de objetos recuperados, se o parâmetro `countOutput` foi utilizado.

[comment]: # ({/7223bab1-2bc18eb2})

[comment]: # ({b41637d2-802b3dd1})
### Exemplos

[comment]: # ({/b41637d2-802b3dd1})

[comment]: # ({3ca44c43-c32b9462})
#### Recuperando dados pelo nome

Recupere todos os dados sobre dois grupos de template chamados "Templates/Databases" e
"Templates/Modules".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "templategroup.get",
    "params": {
        "output": "extend",
        "filter": {
            "name": [
                "Templates/Databases",
                "Templates/Modules"
            ]
        }
    },
    "id": 1
}
```

Resposta:

```json
{
    "jsonrpc": "2.0",
    "result": [
        {
            "groupid": "13",
            "name": "Templates/Databases",
            "uuid": "748ad4d098d447d492bb935c907f652f"
        },
        {
            "groupid": "8",
            "name": "Templates/Modules",
            "uuid": "57b7ae836ca64446ba2c296389c009b7"
        }
    ],
    "id": 1
}
```

[comment]: # ({/3ca44c43-c32b9462})

[comment]: # ({f3cd9368-585b4960})
### Veja também

-   [Template](/manual/api/reference/template/object#template)

[comment]: # ({/f3cd9368-585b4960})

[comment]: # ({9f94aa1e-31239fd5})
### Fonte

CTemplateGroup::get() em *ui/include/classes/api/services/CTemplateGroup.php*.

[comment]: # ({/9f94aa1e-31239fd5})
