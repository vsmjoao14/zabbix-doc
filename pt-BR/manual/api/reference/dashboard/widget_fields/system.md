[comment]: # ({29611942-d8b4b063})
# 25 Informações do sistema

[comment]: # ({/29611942-d8b4b063})

[comment]: # ({59265e87-acdd6f8c})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget do dashboard permitem configurar o widget [*Informações do sistema*](/manual/web_interface/frontend_sections/dashboards/widgets/system) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Informações do sistema*, consulte o comportamento dos parâmetros descrito nas tabelas abaixo.
:::

[comment]: # ({/59265e87-acdd6f8c})

[comment]: # ({1226d1f5-59ca3d9b})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Informações do sistema*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - *(padrão)* 15 minutos.|
|*Mostrar*|0|info_type|0 - *(padrão)* Estatísticas do sistema;<br>1 - Nós de alta disponibilidade.|
|*Mostrar detalhes da verificação de atualização de software*|0|show_software_update_check_details|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se [`AllowSoftwareUpdateCheck`](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) na configuração do Zabbix server estiver habilitado e *Mostrar* estiver definido como "Estatísticas do sistema"|

[comment]: # ({/1226d1f5-59ca3d9b})

[comment]: # ({78ff2b0f-c23d8683})
### Exemplos

Os exemplos a seguir visam apenas descrever a configuração dos objetos de campo do widget do painel para o widget *Informações do sistema*.
Para obter mais informações sobre como configurar um painel, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/78ff2b0f-c23d8683})

[comment]: # ({0cfa7dc7-91f3e344})
#### Configurando um widget *Informações do sistema*

Configure um widget *Informações do sistema* que exibe estatísticas do sistema com um intervalo de atualização de 10 minutos e verificação de atualização de software ativada.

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
                        "type": "systeminfo",
                        "name": "System information",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "rf_rate",
                                "value": 600
                            },
                            {
                                "type": 0,
                                "name": "show_software_update_check_details",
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

[comment]: # ({/0cfa7dc7-91f3e344})

[comment]: # ({e9d30322-ee77e7cb})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-ee77e7cb})
