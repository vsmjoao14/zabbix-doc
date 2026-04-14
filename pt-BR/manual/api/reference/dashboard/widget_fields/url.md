[comment]: # ({935965bf-0cec15ee})
# 29 URL

[comment]: # ({/935965bf-0cec15ee})

[comment]: # ({44743321-103f7d14})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*URL*](/manual/web_interface/frontend_sections/dashboards/widgets/url) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *URL*, consulte o comportamento do parâmetro descrito nas tabelas abaixo.
:::

[comment]: # ({/44743321-103f7d14})

[comment]: # ({5944f4ec-df854d95})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *URL*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - *(padrão)* Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*URL*|1|url|String de URL válida.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|*Substituir host*|1|override_hostid.\_reference|`ABCDE._hostid` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados para hosts;<br>`DASHBOARD._hostid` - define o [seletor *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) do dashboard como fonte de dados para hosts.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|

[comment]: # ({/5944f4ec-df854d95})

[comment]: # ({b34af70f-44ecbf19})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget de dashboard para o widget *URL*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/b34af70f-44ecbf19})

[comment]: # ({6aa26102-34af51c0})
#### Configurando um widget *URL*

Configure um widget *URL* que exibe a página inicial do manual do Zabbix.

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
                        "type": "url",
                        "name": "URL",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 1,
                                "name": "url",
                                "value": "https://www.zabbix.com/documentation/7.0/en"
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

[comment]: # ({/6aa26102-34af51c0})

[comment]: # ({e9d30322-c2753f05})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-c2753f05})
