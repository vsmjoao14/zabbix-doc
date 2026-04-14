[comment]: # ({ff645e36-8569d199})
# 19 Árvore de navegação do mapa

[comment]: # ({/ff645e36-8569d199})

[comment]: # ({47356624-ec996e0f})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*Árvore de navegação de mapas*](/manual/web_interface/frontend_sections/dashboards/widgets/map_tree) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Árvore de navegação de mapas*, consulte o comportamento dos parâmetros descrito nas tabelas abaixo.
:::

[comment]: # ({/47356624-ec996e0f})

[comment]: # ({3661e361-42ce0b0b})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Árvore de navegação do mapa*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - *(padrão)* 15 minutos.|
|*Mostrar mapas indisponíveis*|1|show_unavailable|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Referência*|1|reference|Qualquer valor de string consistindo de 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser único dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

Os seguintes parâmetros são suportados para configurar os elementos da árvore de navegação do mapa.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Nome*|1|navtree.1.name|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade define o número do elemento.|
|*Mapa vinculado*|8|navtree.1.sysmapid|ID do [Mapa](/manual/api/reference/map/get).<br><br>Nota: O número no nome da propriedade referencia o elemento ao qual o mapa está vinculado.|
|*Parâmetros para criar hierarquia de elementos*|0|navtree.1.parent|Número do elemento pai.<br><br>Nota: O número no nome da propriedade referencia o elemento filho. O valor da propriedade referencia o elemento pai.|
|^|0|navtree.1.order|Posição do elemento na árvore de navegação do mapa.<br><br>Nota: O número no nome da propriedade referencia o número do elemento. O valor da propriedade referencia a posição do elemento na árvore de navegação do mapa. A posição do elemento pai é determinada dentro de toda a árvore de navegação do mapa. A posição do elemento filho é determinada dentro do elemento pai.|

[comment]: # ({/3661e361-42ce0b0b})

[comment]: # ({a85f5889-825e97c6})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do painel para o widget *Árvore de navegação do mapa*.
Para obter mais informações sobre como configurar um painel, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/a85f5889-825e97c6})

[comment]: # ({16a2ea11-6aecc153})
#### Configurando um widget *Árvore de navegação de mapas*

Configure um widget *Árvore de navegação de mapas* que exibe a seguinte árvore de navegação de mapas:

-   Elemento A
    - Elemento A1
    - Elemento A2
-   Elemento B
    - Elemento B1 (contém o mapa vinculado "1" que pode ser exibido em um [*widget de mapa* vinculado](/manual/api/reference/dashboard/widget_fields/map#configuring-a-linked-map-widget))
    - Elemento B2
-   Elemento C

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
                        "type": "navtree",
                        "name": "Map navigation tree",
                        "x": 0,
                        "y": 0,
                        "width": 18,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 1,
                                "name": "navtree.1.name",
                                "value": "Element A"
                            },
                            {
                                "type": 1,
                                "name": "navtree.2.name",
                                "value": "Element B"
                            },
                            {
                                "type": 1,
                                "name": "navtree.3.name",
                                "value": "Element C"
                            },
                            {
                                "type": 1,
                                "name": "navtree.4.name",
                                "value": "Element A1"
                            },
                            {
                                "type": 1,
                                "name": "navtree.5.name",
                                "value": "Element A2"
                            },
                            {
                                "type": 1,
                                "name": "navtree.6.name",
                                "value": "Element B1"
                            },
                            {
                                "type": 1,
                                "name": "navtree.7.name",
                                "value": "Element B2"
                            },
                            {
                                "type": 0,
                                "name": "navtree.4.parent",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "navtree.5.parent",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "navtree.6.parent",
                                "value": 2
                            },
                            {
                                "type": 0,
                                "name": "navtree.7.parent",
                                "value": 2
                            },
                            {
                                "type": 0,
                                "name": "navtree.1.order",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "navtree.2.order",
                                "value": 2
                            },
                            {
                                "type": 0,
                                "name": "navtree.3.order",
                                "value": 3
                            },
                            {
                                "type": 0,
                                "name": "navtree.4.order",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "navtree.5.order",
                                "value": 2
                            },
                            {
                                "type": 0,
                                "name": "navtree.6.order",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "navtree.7.order",
                                "value": 2
                            },
                            {
                                "type": 8,
                                "name": "navtree.6.sysmapid",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "reference",
                                "value": "HJQXF"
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

[comment]: # ({/16a2ea11-6aecc153})

[comment]: # ({8013fe94-f1112a5e})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)
-   [Mapa](/manual/api/reference/dashboard/widget_fields/map)

[comment]: # ({/8013fe94-f1112a5e})
