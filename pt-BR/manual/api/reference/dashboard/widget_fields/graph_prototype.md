[comment]: # ({09f5b760-2be71f02})
# 11 Protótipo de gráfico

[comment]: # ({/09f5b760-2be71f02})

[comment]: # ({42eb93ed-4ce2099a})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget do dashboard permitem configurar o widget [*Protótipo de gráfico*](/manual/web_interface/frontend_sections/dashboards/widgets/graph_prototype) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Protótipo de gráfico*, consulte o comportamento do parâmetro descrito nas tabelas abaixo.
:::

[comment]: # ({/42eb93ed-4ce2099a})

[comment]: # ({30d7fc2f-83184d1c})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Protótipo de gráfico*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|-----|-|-----|-------------------|
|*Intervalo de atualização*|<|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Fonte*|<|0|source_type|2 - *(padrão)* Protótipo de gráfico;<br>3 - Protótipo de gráfico simples.|
|*Protótipo de gráfico*|<|7|graphid.0|ID do [Protótipo de gráfico](/manual/api/reference/graphprototype/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Fonte* estiver definida como "Protótipo de gráfico"|
|*Protótipo de item*|<|5|itemid.0|ID do [Protótipo de item](/manual/api/reference/itemprototype/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Fonte* estiver definida como "Protótipo de gráfico simples"|
|*Período de tempo*|<|1|time_period.\_reference|`DASHBOARD._timeperiod` - define o [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) como fonte de dados;<br>`ABCDE._timeperiod` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados.<br><br>Padrão: `DASHBOARD._timeperiod`<br><br>Alternativamente, você pode definir o período de tempo apenas nos parâmetros *De* e *Até*.|
|<|*De*|1|time_period.from|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.to` estiver definido|
|^|*Até*|1|time_period.to|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.from` estiver definido|
|*Exibir legenda*|<|0|show_legend|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Sobrescrever host*|<|1|override_hostid.\_reference|`ABCDE._hostid` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados para hosts;<br>`DASHBOARD._hostid` - define o [seletor de *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) do dashboard como fonte de dados para hosts.<br><br>Este parâmetro não é suportado ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Colunas*|<|0|columns|Os valores possíveis variam de 1-24.<br><br> Padrão: 2.|
|*Linhas*|<|0|rows|Os valores possíveis variam de 1-16.<br><br> Padrão: 1.|
|*Referência*|<|1|reference|Qualquer valor de string composto por 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser exclusivo dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/30d7fc2f-83184d1c})

[comment]: # ({bc39c20a-df884afa})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do dashboard para o widget *Protótipo de gráfico*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/bc39c20a-df884afa})

[comment]: # ({247e9c9f-826a8d29})
#### Configurando um widget *Protótipo de gráfico*

Configure um widget *Protótipo de gráfico* que exibe uma grade de 3 gráficos (3 colunas, 1 linha) criados a partir de um protótipo de item (ID: "42316") por descoberta de baixo nível.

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
                        "type": "graphprototype",
                        "name": "Graph prototype",
                        "x": 0,
                        "y": 0,
                        "width": 48,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "source_type",
                                "value": 3
                            },
                            {
                                "type": 5,
                                "name": "itemid.0",
                                "value": 42316
                            },
                            {
                                "type": 0,
                                "name": "columns",
                                "value": 3
                            },
                            {
                                "type": 1,
                                "name": "reference",
                                "value": "OPQWX"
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

[comment]: # ({/247e9c9f-826a8d29})

[comment]: # ({e9d30322-46917953})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-46917953})
