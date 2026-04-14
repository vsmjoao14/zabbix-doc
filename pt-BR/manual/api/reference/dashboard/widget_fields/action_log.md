[comment]: # ({38b63d3a-e5b69436})
# 1 Log de ação

[comment]: # ({/38b63d3a-e5b69436})

[comment]: # ({099dbeb6-7950f8a2})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget do dashboard permitem configurar o widget [*Action log*](/manual/web_interface/frontend_sections/dashboards/widgets/action_log) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Action log*, consulte o comportamento do parâmetro descrito nas tabelas abaixo.
:::

[comment]: # ({/099dbeb6-7950f8a2})

[comment]: # ({351a02b1-74bdffdc})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Log de ações*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|-----|-|-----|-------------------|
|*Intervalo de atualização*|<|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Destinatários*|<|11|userids.0|ID do [Usuário](/manual/api/reference/user/get).<br><br>Nota: Para configurar vários usuários, crie um objeto de campo de widget de dashboard para cada usuário com um número incrementado no nome da propriedade.|
|*Ações*|<|12|actionids.0|ID da [Ação](/manual/api/reference/action/get).<br><br>Nota: Para configurar várias ações, crie um objeto de campo de widget de dashboard para cada ação com um número incrementado no nome da propriedade.|
|*Tipos de mídia*|<|13|mediatypeids.0|ID do [Tipo de mídia](/manual/api/reference/mediatype/get).<br><br>Nota: Para configurar vários tipos de mídia, crie um objeto de campo de widget de dashboard para cada tipo de mídia com um número incrementado no nome da propriedade.|
|*Status*|<|0|statuses.0|0 - Em andamento;<br>1 - Enviado/Executado;<br>2 - Falhou.<br><br>Nota: Para configurar vários valores, crie um objeto de campo de widget de dashboard para cada valor com um número incrementado no nome da propriedade.|
|*String de pesquisa*|<|1|message|Qualquer valor de string.|
|*Período de tempo*|<|1|time_period.\_reference|`DASHBOARD._timeperiod` - define o [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) como fonte de dados;<br>`ABCDE._timeperiod` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados.<br><br>Padrão: `DASHBOARD._timeperiod`<br><br>Alternativamente, você pode definir o período de tempo apenas nos parâmetros *De* e *Até*.|
|<|*De*|1|time_period.from|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.to` estiver definido|
|^|*Até*|1|time_period.to|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.from` estiver definido|
|*Ordenar entradas por*|<|0|sort_triggers|3 - Tempo (ascendente);<br>4 - *(padrão)* Tempo (descendente);<br>5 - Tipo (ascendente);<br>6 - Tipo (descendente);<br>7 - Status (ascendente);<br>8 - Status (descendente);<br>11 - Destinatário (ascendente);<br>12 - Destinatário (descendente).|
|*Mostrar linhas*|<|0|show_lines|Os valores possíveis variam de 1-100.<br><br>Padrão: 25.|

[comment]: # ({/351a02b1-74bdffdc})

[comment]: # ({211d52e5-2dd9270a})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do painel para o widget *Action log*.
Para obter mais informações sobre como configurar um painel, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/211d52e5-2dd9270a})

[comment]: # ({93e6111e-bf9fdcfc})
#### Configurando um widget *Action log*

Configure um widget *Action log* que exibe 10 entradas de detalhes de operações de ação, ordenadas por hora (em ordem crescente).
Além disso, exiba detalhes apenas para aquelas operações de ação que tentaram enviar um e-mail para o usuário "1", mas não tiveram sucesso.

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
                        "type": "actionlog",
                        "name": "Action log",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "show_lines",
                                "value": 10
                            },
                            {
                                "type": 0,
                                "name": "sort_triggers",
                                "value": 3
                            },
                            {
                                "type": 11,
                                "name": "userids.0",
                                "value": 1
                            },
                            {
                                "type": 13,
                                "name": "mediatypeids.0",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "statuses.0",
                                "value": 2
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

[comment]: # ({/93e6111e-bf9fdcfc})

[comment]: # ({e9d30322-5780d59d})
### Veja também

-   [Campo de widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-5780d59d})
