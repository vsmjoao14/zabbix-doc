[comment]: # ({e66cbe53-a55a0f20})
# 10 Gráfico (clássico)

[comment]: # ({/e66cbe53-a55a0f20})

[comment]: # ({ca0f9b93-028866a6})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget do dashboard permitem configurar o widget [*Gráfico (clássico)*](/manual/web_interface/frontend_sections/dashboards/widgets/graph_classic) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Gráfico (clássico)*, consulte o comportamento dos parâmetros descrito nas tabelas abaixo.
:::

[comment]: # ({/ca0f9b93-028866a6})

[comment]: # ({b5d1ac50-f319d6dc})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Gráfico (clássico)*.

|Parâmetro|<|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-|-----|-|-----|-------------------|
|*Intervalo de atualização*|<|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Fonte*|<|0|source_type|0 - *(padrão)* Gráfico;<br>1 - Gráfico simples.|
|*Gráfico*|<|6|graphid.0|ID do [Gráfico](/manual/api/reference/graph/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Fonte* estiver definida como "Gráfico"|
|<|*Gráfico (Widget)*|1|graphid.\_reference|Em vez do ID do [Gráfico](/manual/api/reference/graph/get):<br>`ABCDE._graphid` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para gráficos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Fonte* estiver definida como "Gráfico simples" e *Gráfico* não estiver definido|
|*Item*|<|4|itemid.0|ID do [Item](/manual/api/reference/item/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Fonte* estiver definida como "Gráfico simples" e *Item (Widget)* não estiver definido|
|<|*Item (Widget)*|1|itemid.\_reference|Em vez do ID do [Item](/manual/api/reference/item/get):<br>`ABCDE._itemid` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para items.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Fonte* estiver definida como "Gráfico simples" e *Item* não estiver definido|
|*Período de tempo*|<|1|time_period.\_reference|`DASHBOARD._timeperiod` - defina o [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) como a fonte de dados;<br>`ABCDE._timeperiod` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados.<br><br>Padrão: `DASHBOARD._timeperiod`<br><br>Alternativamente, você pode definir o período de tempo apenas nos parâmetros *De* e *Até*.|
|<|*De*|1|time_period.from|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.to` estiver definido|
|^|*Até*|1|time_period.to|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.from` estiver definido|
|*Exibir legenda*|<|0|show_legend|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Sobrescrever host*|<|1|override_hostid.\_reference|`ABCDE._hostid` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para hosts;<br>`DASHBOARD._hostid` - defina o [seletor de *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) do dashboard como a fonte de dados para hosts.<br><br>Este parâmetro não é suportado ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Referência*|<|1|reference|Qualquer valor de string composto por 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser exclusivo dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/b5d1ac50-f319d6dc})

[comment]: # ({b74496a7-313ae2b7})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget de dashboard para o widget *Gráfico (clássico)*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/b74496a7-313ae2b7})

[comment]: # ({8071c2ec-a6ab08a1})
#### Configurando um widget *Gráfico (clássico)*

Configure um widget *Gráfico (clássico)* que exibe um gráfico simples para o item "42269".

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dashboard.create",
    "params": {
        "name": "My dashboard",
        "display_period": 30,
        "auto_start": 1,
        "pages": [
            {
                "widgets": [
                    {
                        "type": "graph",
                        "name": "Graph (classic)",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "source_type",
                                "value": 1
                            },
                            {
                                "type": 4,
                                "name": "itemid.0",
                                "value": 42269
                            },
                            {
                                "type": 1,
                                "name": "reference",
                                "value": "RSTUV"
                            }
                        ]
                    }
                ]
            }
        ],
        "userGroups": [
            {
                "usrgrpid": 7,
                "permission": 2
            }
        ],
        "users": [
            {
                "userid": 1,
                "permission": 3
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
        "dashboardids": [
            "3"
        ]
    },
    "id": 1
}
```

[comment]: # ({/8071c2ec-a6ab08a1})

[comment]: # ({e9d30322-c57c98c8})
### Veja também

-   [Campo de widget de dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-c57c98c8})
