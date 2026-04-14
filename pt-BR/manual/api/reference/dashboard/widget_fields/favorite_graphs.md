[comment]: # ({1b514b16-fb4eeabf})
# 5 Gráficos favoritos

[comment]: # ({/1b514b16-fb4eeabf})

[comment]: # ({6352d862-40650cb4})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo de widget de dashboard permitem configurar o widget [*Gráficos favoritos*](/manual/web_interface/frontend_sections/dashboards/widgets/favorite_graphs) nos métodos `dashboard.create` e `dashboard.update`.

[comment]: # ({/6352d862-40650cb4})

[comment]: # ({974460e7-8dfaf481})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Gráficos favoritos*.

|Parâmetro|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - *(padrão)* 15 minutos.|

[comment]: # ({/974460e7-8dfaf481})

[comment]: # ({42f6967e-5ce1276c})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do dashboard para o widget *Gráficos favoritos*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/42f6967e-5ce1276c})

[comment]: # ({73e496b5-80db0acb})
#### Configurando um widget *Gráficos favoritos*

Configure um widget *Gráficos favoritos* com o intervalo de atualização definido para 10 minutos.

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
                        "type": "favgraphs",
                        "name": "Favorite graphs",
                        "x": 0,
                        "y": 0,
                        "width": 12,
                        "height": 3,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "rf_rate",
                                "value": 600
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

[comment]: # ({/73e496b5-80db0acb})

[comment]: # ({e9d30322-24a59ae7})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-24a59ae7})
