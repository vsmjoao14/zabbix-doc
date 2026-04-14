[comment]: # ({563db206-534d39c6})
# 6 Mapas favoritos

[comment]: # ({/563db206-534d39c6})

[comment]: # ({59be3abe-84098726})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo de widget de dashboard permitem configurar o widget [*Mapas favoritos*](/manual/web_interface/frontend_sections/dashboards/widgets/favorite_maps) nos métodos `dashboard.create` e `dashboard.update`.

[comment]: # ({/59be3abe-84098726})

[comment]: # ({49829f3f-7c9dc890})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Mapas favoritos*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - *(padrão)* 15 minutos.|

[comment]: # ({/49829f3f-7c9dc890})

[comment]: # ({09fc685e-8d90edd1})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do dashboard para o widget *Mapas favoritos*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/09fc685e-8d90edd1})

[comment]: # ({bc2bea94-cca60ae7})
#### Configurando um widget *Mapas favoritos*

Configure um widget *Mapas favoritos* com o intervalo de atualização definido para 10 minutos.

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
                        "type": "favmaps",
                        "name": "Favorite maps",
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

[comment]: # ({/bc2bea94-cca60ae7})

[comment]: # ({e9d30322-3b9216d7})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-3b9216d7})
