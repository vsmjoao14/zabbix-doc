[comment]: # ({3170cb57-6acd087d})
# 24 Relatório de SLA

[comment]: # ({/3170cb57-6acd087d})

[comment]: # ({df4b95aa-b112d173})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo de widget de dashboard permitem configurar o widget [*Relatório de SLA*](/manual/web_interface/frontend_sections/dashboards/widgets/sla_report) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Relatório de SLA*, consulte o comportamento dos parâmetros descritos nas tabelas abaixo.
:::

[comment]: # ({/df4b95aa-b112d173})

[comment]: # ({38e4bb72-b48fed5a})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Relatório de SLA*.

|Parâmetro|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - *(padrão)* Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*SLA*|10|slaid.0|ID do [SLA](/manual/api/reference/sla/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|*Serviço*|9|serviceid.0|ID do [Serviço](/manual/api/reference/service/get).|
|*Mostrar períodos*|0|show_periods|Os valores possíveis variam de 1 a 100.<br><br>Padrão: 20.|
|*De*|1|date_from|String de data válida no formato `YYYY-MM-DD`.<br>[Datas relativas](/manual/web_interface/time_period_selector) com modificadores `d`, `w`, `M`, `y` (por exemplo, `now`, `now/d`, `now/w-1w`, etc.) são suportadas.|
|*Até*|1|date_to|String de data válida no formato `YYYY-MM-DD`.<br>[Datas relativas](/manual/web_interface/time_period_selector) com modificadores `d`, `w`, `M`, `y` (por exemplo, `now`, `now/d`, `now/w-1w`, etc.) são suportadas.|

[comment]: # ({/38e4bb72-b48fed5a})

[comment]: # ({a1887e00-50899945})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do painel para o widget *Relatório de SLA*.
Para obter mais informações sobre como configurar um painel, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/a1887e00-50899945})

[comment]: # ({00863279-d501029a})
#### Configurando um widget *Relatório de SLA*

Configure um widget *Relatório de SLA* que exibe o relatório de SLA para o serviço "2" do SLA "4" para o período dos últimos 30 dias.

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
                        "type": "slareport",
                        "name": "SLA report",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 10,
                                "name": "slaid.0",
                                "value": 4
                            },
                            {
                                "type": 9,
                                "name": "serviceid.0",
                                "value": 2
                            },
                            {
                                "type": 1,
                                "name": "date_from",
                                "value": "now-30d"
                            },
                            {
                                "type": 1,
                                "name": "date_to",
                                "value": "now"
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

[comment]: # ({/00863279-d501029a})

[comment]: # ({e9d30322-ccbde9ad})
### Consulte também

-   [Dashboard widget field](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-ccbde9ad})
