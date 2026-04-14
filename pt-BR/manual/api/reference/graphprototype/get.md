[comment]: # ({6a93039d-6a93039d})
## graphprototype.get

[comment]: # ({/6a93039d-6a93039d})

[comment]: # ({aeecab61-27b69e53})
### Descrição

`integer/array graphprototype.get(object parameters)`

O método permite recuperar protótipos de gráficos de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/aeecab61-27b69e53})

[comment]: # ({9ef8915f-de0f74af})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|discoveryids|ID/array|Retorna apenas protótipos de gráficos que pertencem às regras de descoberta fornecidas.|
|graphids|ID/array|Retorna apenas protótipos de gráficos com os IDs fornecidos.|
|groupids|ID/array|Retorna apenas protótipos de gráficos que pertencem a hosts ou templates nos grupos de hosts ou grupos de templates fornecidos.|
|hostids|ID/array|Retorna apenas protótipos de gráficos que pertencem aos hosts fornecidos.|
|inherited|boolean|Se definido como `true`, retorna apenas protótipos de gráficos herdados de um template.|
|itemids|ID/array|Retorna apenas protótipos de gráficos que contêm os protótipos de item fornecidos.|
|templated|boolean|Se definido como `true`, retorna apenas protótipos de gráficos que pertencem a templates.|
|templateids|ID/array|Retorna apenas protótipos de gráficos que pertencem aos templates fornecidos.|
|selectDiscoveryRule|query|Retorna uma propriedade [`discoveryRule`](/manual/api/reference/discoveryrule/object#lld-rule) com a regra LLD à qual o protótipo de gráfico pertence.|
|selectGraphItems|query|Retorna uma propriedade [`gitems`](/manual/api/reference/graphitem/object) com os itens de gráfico usados no protótipo de gráfico.|
|selectHostGroups|query|Retorna uma propriedade [`hostgroups`](/manual/api/reference/hostgroup/object) com os grupos de hosts aos quais o protótipo de gráfico pertence.|
|selectHosts|query|Retorna uma propriedade [`hosts`](/manual/api/reference/host/object) com os hosts aos quais o protótipo de gráfico pertence.|
|selectItems|query|Retorna uma propriedade `items` com os [items](/manual/api/reference/item/object) e [protótipos de item](/manual/api/reference/itemprototype/object) usados no protótipo de gráfico.|
|selectTemplateGroups|query|Retorna uma propriedade [`templategroups`](/manual/api/reference/templategroup/object) com os grupos de templates aos quais o protótipo de gráfico pertence.|
|selectTemplates|query|Retorna uma propriedade [`templates`](/manual/api/reference/template/object) com os templates aos quais o protótipo de gráfico pertence.|
|filter|object|Retorna apenas os resultados que correspondem exatamente ao filtro fornecido.<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são um único valor ou um array de valores para comparar.<br><br>Não suporta propriedades do tipo de dado `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Suporta propriedades adicionais:<br>`host` - nome técnico do host ao qual o protótipo de gráfico pertence;<br>`hostid` - ID do host ao qual o protótipo de gráfico pertence.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `graphid`, `name`, `graphtype`, `discovered`.|
|countOutput|boolean|Estes parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
|editable|boolean|^|
|excludeSearch|boolean|^|
|limit|integer|^|
|output|query|^|
|preservekeys|boolean|^|
|search|object|^|
|searchByAny|boolean|^|
|searchWildcardsEnabled|boolean|^|
|sortorder|string/array|^|
|startSearch|boolean|^|
|selectGroups<br>(deprecated)|query|Este parâmetro está obsoleto, por favor use `selectHostGroups` ou `selectTemplateGroups`.<br>Retorna uma propriedade `groups` com os grupos de hosts e grupos de templates aos quais o protótipo de gráfico pertence.|

[comment]: # ({/9ef8915f-de0f74af})

[comment]: # ({7223bab1-7223bab1})
### Valores de retorno

`(integer/array)` Retorna:

- uma matriz de objetos;
- a contagem de objetos recuperados, se o parâmetro `countOutput` tiver
    sido usado.

[comment]: # ({/7223bab1-7223bab1})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({9b08fedb-62edff03})
#### Recuperando protótipos de gráficos de uma regra LLD

Recupere todos os protótipos de gráficos de uma regra LLD.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graphprototype.get",
    "params": {
        "output": "extend",
        "discoveryids": "27426"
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
            "graphid": "1017",
            "name": "Disk space usage {#FSNAME}",
            "width": "600",
            "height": "340",
            "yaxismin": "0.0000",
            "yaxismax": "0.0000",
            "templateid": "442",
            "show_work_period": "0",
            "show_triggers": "0",
            "graphtype": "2",
            "show_legend": "1",
            "show_3d": "1",
            "percent_left": "0.0000",
            "percent_right": "0.0000",
            "ymin_type": "0",
            "ymax_type": "0",
            "ymin_itemid": "0",
            "ymax_itemid": "0",
            "discover": "0"
        }
    ],
    "id": 1
}
```

[comment]: # ({/9b08fedb-62edff03})

[comment]: # ({7b8d40e8-e4f96e80})
### Veja também

-   [Regra de descoberta](/manual/api/reference/discoveryrule/object#discovery-rule)
-   [Item do gráfico](/manual/api/reference/graphitem/object#graph-item)
-   [Item](/manual/api/reference/item/object#item)
-   [Host](/manual/api/reference/host/object#host)
-   [Grupo de hosts](/manual/api/reference/hostgroup/object#host-group)
-   [Template](/manual/api/reference/template/object#template)
-   [Grupo de templates](/manual/api/reference/templategroup/object#template-group)

[comment]: # ({/7b8d40e8-e4f96e80})

[comment]: # ({fc80fda8-fc80fda8})
### Fonte

CGraphPrototype::get() in
*ui/include/classes/api/services/CGraphPrototype.php*.

[comment]: # ({/fc80fda8-fc80fda8})
