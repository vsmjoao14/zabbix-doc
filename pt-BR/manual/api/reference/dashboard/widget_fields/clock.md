[comment]: # ({7074b2d8-be6356d8})
# 2 Relógio (clock)

[comment]: # ({/7074b2d8-be6356d8})

[comment]: # ({4044e835-9d7a8838})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*Relógio*](/manual/web_interface/frontend_sections/dashboards/widgets/clock) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Relógio*, consulte o comportamento dos parâmetros descritos nas tabelas abaixo.
:::

[comment]: # ({/4044e835-9d7a8838})

[comment]: # ({ec52e598-28857267})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Clock*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - *(padrão)* 15 minutos.|
|*Tipo de hora*|0|time_type|0 - *(padrão)* Hora local;<br>1 - Hora do servidor;<br>2 - Hora do host.|
|*Tipo de relógio*|0|clock_type|0 - *(padrão)* Analógico;<br>1 - Digital.|

Os seguintes parâmetros são suportados se o *Tipo de hora* estiver definido como "Hora do host".

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Item*|4|itemid.0|ID do [item](/manual/api/reference/item/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

Os seguintes parâmetros são suportados se o *Tipo de relógio* estiver definido como "Digital".

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Mostrar*|0|show.0|1 - Data;<br>2 - *(padrão)* Hora;<br>3 - Fuso horário.<br><br>Observação: Para configurar vários valores, crie um objeto de campo de widget de dashboard para cada valor com um número incrementado no nome da propriedade.|

[comment]: # ({/ec52e598-28857267})

[comment]: # ({7cfdce97-ab3ddf88})
#### Configuração avançada

Os seguintes parâmetros de configuração avançada são suportados se o *Tipo de relógio* estiver definido como "Digital".

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Cor de fundo*|1|bg_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|

[comment]: # ({/7cfdce97-ab3ddf88})

[comment]: # ({557d1498-9f05ef41})
##### Data

Os seguintes parâmetros de configuração avançada são suportados se o *Tipo de relógio* estiver definido como "Digital" e *Mostrar* estiver definido como "Data".

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Negrito*|0|date_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Cor*|1|date_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|

[comment]: # ({/557d1498-9f05ef41})

[comment]: # ({d2ce0251-76db53db})
##### Hora

Os seguintes parâmetros de configuração avançada são suportados se o *Tipo de relógio* estiver definido como "Digital" e *Mostrar* estiver definido como "Hora".

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Negrito*|0|time_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Cor*|1|time_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|*Segundos*|0|time_sec|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Formato*|0|time_format|0 - *(padrão)* 24 horas;<br>1 - 12 horas.|

[comment]: # ({/d2ce0251-76db53db})

[comment]: # ({53435cd2-b6649dee})
##### Fuso horário

Os seguintes parâmetros de configuração avançada são suportados se o *Tipo de relógio* estiver definido como "Digital" e *Mostrar* estiver definido como "Fuso horário".

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Negrito*|0|tzone_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Cor*|1|tzone_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|*Fuso horário*|1|tzone_timezone|String de fuso horário válida (por exemplo, `Europe/Riga`, `system`, `UTC`, etc.). Para a lista completa de fusos horários suportados, consulte a [documentação do PHP](https://www.php.net/manual/pt_BR/timezones.php).<br><br>Padrão: `local`.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Tipo de hora* estiver definido como "Hora local" ou "Hora do servidor"|
|*Formato*|0|tzone_format|0 - *(padrão)* Curto;<br>1 - Completo.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Tipo de hora* estiver definido como "Hora local" ou "Hora do servidor"|

[comment]: # ({/53435cd2-b6649dee})

[comment]: # ({7b4615c3-3b5604a0})
### Exemplos

Os seguintes exemplos visam apenas descrever a configuração do campo objetos de dashboard widget para o o widget *relógio* (clock). Para mais informações sobre configuração de deshboard, veja [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/7b4615c3-3b5604a0})

[comment]: # ({31efb49f-4be326f4})
#### Configurando um widget *Clock*

Configure um widget *Clock* que exibe a data, hora e fuso horário local em um relógio digital personalizado.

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
                        "type": "clock",
                        "name": "Clock",
                        "x": 0,
                        "y": 0,
                        "width": 12,
                        "height": 3,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "clock_type",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "show.0",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "show.1",
                                "value": 2
                            },
                            {
                                "type": 0,
                                "name": "show.2",
                                "value": 3
                            },
                            {
                                "type": 1,
                                "name": "date_color",
                                "value": "E1E1E1"
                            },
                            {
                                "type": 0,
                                "name": "time_bold",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "tzone_color",
                                "value": "E1E1E1"
                            },
                            {
                                "type": 1,
                                "name": "tzone_timezone",
                                "value": "Europe/Riga"
                            },
                            {
                                "type": 0,
                                "name": "tzone_format",
                                "value": 1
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

[comment]: # ({/31efb49f-4be326f4})

[comment]: # ({e9d30322-c9d720b7})
## Veja também

-[Campo widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-[`dashboard.create`](/manual/api/reference/dashboard/create)
-[`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-c9d720b7})
