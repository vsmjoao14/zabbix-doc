[comment]: # ({cdc53a5f-cdc53a5f})
## graph.get

[comment]: # ({/cdc53a5f-cdc53a5f})

[comment]: # ({b80d99e9-d2f8406d})
### Descrição

`integer/array graph.get(object parameters)`

O método permite recuperar gráficos de acordo com os parâmetros fornecidos.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Veja [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para mais informações.
:::

[comment]: # ({/b80d99e9-d2f8406d})

[comment]: # ({32e7f0fa-5b1c5b22})
### Parâmetros

`(object)` Parâmetros que definem a saída desejada.

O método suporta os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|graphids|ID/array|Retorna apenas gráficos com os IDs fornecidos.|
|groupids|ID/array|Retorna apenas gráficos que pertencem a hosts ou templates nos grupos de hosts ou grupos de templates fornecidos.|
|templateids|ID/array|Retorna apenas gráficos que pertencem aos templates fornecidos.|
|hostids|ID/array|Retorna apenas gráficos que pertencem aos hosts fornecidos.|
|itemids|ID/array|Retorna apenas gráficos que contêm os items fornecidos.|
|templated|boolean|Se definido como `true`, retorna apenas gráficos que pertencem a templates.|
|inherited|boolean|Se definido como `true`, retorna apenas gráficos herdados de um template.|
|expandName|flag|Expande macros no nome do gráfico.|
|selectHostGroups|query|Retorna uma propriedade [`hostgroups`](/manual/api/reference/hostgroup/object) com os grupos de hosts aos quais o gráfico pertence.|
|selectTemplateGroups|query|Retorna uma propriedade [`templategroups`](/manual/api/reference/templategroup/object) com os grupos de templates aos quais o gráfico pertence.|
|selectTemplates|query|Retorna uma propriedade [`templates`](/manual/api/reference/template/object) com os templates aos quais o gráfico pertence.|
|selectHosts|query|Retorna uma propriedade [`hosts`](/manual/api/reference/host/object) com os hosts aos quais o gráfico pertence.|
|selectItems|query|Retorna uma propriedade [`items`](/manual/api/reference/item/object) com os items usados no gráfico.|
|selectGraphDiscovery|query|Retorna uma propriedade `graphDiscovery` com o objeto de descoberta de gráfico. O objeto de descoberta de gráfico vincula o gráfico a um protótipo de gráfico a partir do qual ele foi criado.<br><br>Possui as seguintes propriedades:<br>`graphid` - `(ID)` ID do gráfico;<br>`parent_graphid` - `(ID)` ID do protótipo de gráfico a partir do qual o gráfico foi criado;<br>`lastcheck` - `(timestamp)` hora em que o gráfico foi descoberto pela última vez;<br>`status` - `(int)` status da descoberta do gráfico:<br>0 - *(padrão)* gráfico descoberto,<br>1 - gráfico não é mais descoberto;<br>`ts_delete` - `(timestamp)` hora em que um gráfico que não é mais descoberto será excluído.|
|selectGraphItems|query|Retorna uma propriedade [`gitems`](/manual/api/reference/graphitem/object) com os items usados no gráfico.|
|selectDiscoveryRule|query|Retorna uma propriedade [`discoveryRule`](/manual/api/reference/drule/object) com a regra de descoberta de baixo nível que criou o gráfico.|
|filter|object|Retorna apenas os resultados que correspondem exatamente ao filtro fornecido.<br><br>Aceita um objeto, onde as chaves são nomes de propriedades e os valores são um único valor ou um array de valores para comparar.<br><br>Não suporta propriedades do tipo de dado `text` [data type](/manual/api/reference_commentary#data-types).<br><br>Suporta propriedades adicionais:<br>`host` - nome técnico do host ao qual o gráfico pertence;<br>`hostid` - ID do host ao qual o gráfico pertence.|
|sortfield|string/array|Ordena o resultado pelas propriedades fornecidas.<br><br>Valores possíveis: `graphid`, `name`, `graphtype`.|
|countOutput|boolean|Esses parâmetros são descritos no [comentário de referência](/manual/api/reference_commentary#common-get-method-parameters).|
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
|selectGroups<br>(obsoleto)|query|Este parâmetro está obsoleto, use `selectHostGroups` ou `selectTemplateGroups` em seu lugar.<br>Retorna uma propriedade `groups` com os grupos de hosts e grupos de templates aos quais o gráfico pertence.|

[comment]: # ({/32e7f0fa-5b1c5b22})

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

[comment]: # ({d11e19d3-e7fae381})
#### Recuperando gráficos de hosts

Recupere todos os gráficos do host "10107" e classifique-os por nome.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "graph.get",
    "params": {
        "output": "extend",
        "hostids": 10107,
        "sortfield": "name"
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
            "graphid": "612",
            "name": "CPU jumps",
            "width": "900",
            "height": "200",
            "yaxismin": "0",
            "yaxismax": "100",
            "templateid": "439",
            "show_work_period": "1",
            "show_triggers": "1",
            "graphtype": "0",
            "show_legend": "1",
            "show_3d": "0",
            "percent_left": "0",
            "percent_right": "0",
            "ymin_type": "0",
            "ymax_type": "0",
            "ymin_itemid": "0",
            "ymax_itemid": "0",
            "flags": "0"
        },
        {
            "graphid": "613",
            "name": "CPU load",
            "width": "900",
            "height": "200",
            "yaxismin": "0",
            "yaxismax": "100",
            "templateid": "433",
            "show_work_period": "1",
            "show_triggers": "1",
            "graphtype": "0",
            "show_legend": "1",
            "show_3d": "0",
            "percent_left": "0",
            "percent_right": "0",
            "ymin_type": "1",
            "ymax_type": "0",
            "ymin_itemid": "0",
            "ymax_itemid": "0",
            "flags": "0"
        },
        {
            "graphid": "614",
            "name": "CPU utilization",
            "width": "900",
            "height": "200",
            "yaxismin": "0",
            "yaxismax": "100",
            "templateid": "387",
            "show_work_period": "1",
            "show_triggers": "0",
            "graphtype": "1",
            "show_legend": "1",
            "show_3d": "0",
            "percent_left": "0",
            "percent_right": "0",
            "ymin_type": "1",
            "ymax_type": "1",
            "ymin_itemid": "0",
            "ymax_itemid": "0",
            "flags": "0"
        },
        {
            "graphid": "645",
            "name": "Disk space usage /",
            "width": "600",
            "height": "340",
            "yaxismin": "0",
            "yaxismax": "0",
            "templateid": "0",
            "show_work_period": "0",
            "show_triggers": "0",
            "graphtype": "2",
            "show_legend": "1",
            "show_3d": "1",
            "percent_left": "0",
            "percent_right": "0",
            "ymin_type": "0",
            "ymax_type": "0",
            "ymin_itemid": "0",
            "ymax_itemid": "0",
            "flags": "4"
        }
    ],
    "id": 1
}
```

[comment]: # ({/d11e19d3-e7fae381})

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

[comment]: # ({6f7b2d0a-6f7b2d0a})
### Fonte

CGraph::get() em *ui/include/classes/api/services/CGraph.php*.

[comment]: # ({/6f7b2d0a-6f7b2d0a})
