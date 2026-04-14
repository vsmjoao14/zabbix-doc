[comment]: # aside: 2

[comment]: # ({c179cb27-c179cb27})
# dashboard.create (criar dashboard)

[comment]: # ({/c179cb27-c179cb27})

[comment]: # ({62480fae-00970602})
### Descrição

`object dashboard.create(object/array dashboards)`

Este método permite criar novos painéis.

::: noteclassic
Este método está disponível para usuários de qualquer tipo. As permissões para chamar o método podem ser revogadas nas configurações de função do usuário. Consulte [Funções de usuário](/manual/web_interface/frontend_sections/users/user_roles) para obter mais informações.
:::

[comment]: # ({/62480fae-00970602})

[comment]: # ({db685496-df2301b4})
### Parâmetros

`(object/array)` Dashboards a serem criados.

Além das [propriedades padrão do dashboard](object#dashboard),
o método aceita os seguintes parâmetros.

|Parâmetro|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|pages|array|[Páginas do dashboard](object#dashboard-page) a serem criadas para o dashboard. As páginas do dashboard serão ordenadas na mesma ordem especificada.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|users|array|[Compartilhamentos de usuários do dashboard](object#dashboard-user) a serem criados no dashboard.|
|userGroups|array|[Compartilhamentos de grupos de usuários do dashboard](object#dashboard-user-group) a serem criados no dashboard.|

[comment]: # ({/db685496-df2301b4})

[comment]: # ({f460a18e-f460a18e})
### Valores de retorno

`(object)` Retorna um objeto contendo os IDs do criado
painéis sob a propriedade `dashboardids`. A ordem do retorno
Os IDs correspondem à ordem dos painéis passados.

[comment]: # ({/f460a18e-f460a18e})

[comment]: # ({b41637d2-b41637d2})
### Exemplos

[comment]: # ({/b41637d2-b41637d2})

[comment]: # ({edddc7a0-b33dc2ee})
#### Criando um dashboard

Crie um dashboard chamado "My dashboard" com um widget de Problemas com
tags e usando dois tipos de compartilhamento (grupo de usuários e usuário) em uma única
página do dashboard.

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
                        "type": "problems",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 1,
                                "name": "tags.0.tag",
                                "value": "service"
                            },
                            {
                                "type": 0,
                                "name": "tags.0.operator",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "tags.0.value",
                                "value": "zabbix_server"
                            }
                        ]
                    }
                ]
            }
        ],
        "userGroups": [
            {
                "usrgrpid": "7",
                "permission": 2
            }
        ],
        "users": [
            {
                "userid": "4",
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
            "2"
        ]
    },
    "id": 1
}
```

[comment]: # ({/edddc7a0-b33dc2ee})

[comment]: # ({9c4ba6ce-299ae089})
### Veja também

-   [Página do dashboard](object#dashboard-page)
-   [Widget do dashboard](object#dashboard-widget)
-   [Campo do widget do dashboard](object#dashboard-widget-field)
-   [Usuário do dashboard](object#dashboard-user)
-   [Grupo de usuários do dashboard](object#dashboard-user-group)

[comment]: # ({/9c4ba6ce-299ae089})

[comment]: # ({7d488f32-7d488f32})
### Fonte

CDashboard::create() em
*ui/include/classes/api/services/CDashboard.php*.

[comment]: # ({/7d488f32-7d488f32})
