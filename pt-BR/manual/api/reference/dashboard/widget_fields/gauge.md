[comment]: # ({373bf889-7f83c4c7})
# 7 Medidor

[comment]: # ({/373bf889-7f83c4c7})

[comment]: # ({fc686620-1c93902f})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*Gauge*](/manual/web_interface/frontend_sections/dashboards/widgets/gauge) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Gauge*, consulte o comportamento dos parâmetros descritos nas tabelas abaixo.
:::

[comment]: # ({/fc686620-1c93902f})

[comment]: # ({96627dcb-2e17e0ed})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Gauge*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|-----|-|-----|-------------------|
|*Intervalo de atualização*|<|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Item*|<|4|itemid.0|ID do [item](/manual/api/reference/item/get).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Item (Widget)* não estiver definido|
|<|*Item (Widget)*|1|itemid.\_reference|Em vez do ID do [item](/manual/api/reference/item/get):<br>`ABCDE._itemid` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados para os items.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Item* não estiver definido|
|*Mín*|<|1|min|Qualquer valor numérico. [Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados.<br><br>Padrão: "0".|
|*Máx*|<|1|max|Qualquer valor numérico. [Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados.<br><br>Padrão: "100".|
|*Arco de valor*|<|1|value_arc_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|*Fundo do arco*|<|1|empty_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|*Fundo*|<|1|bg_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|*Mostrar*|<|0|show.0|1 - Descrição;<br>2 - Valor;<br>3 - Ponteiro;<br>4 - Escala;<br>5 - Arco de valor.<br><br>Observação: Para configurar vários valores, crie um objeto de campo de widget de dashboard para cada valor com um número incrementado no nome da propriedade.<br><br>Padrão: 1, 2, 4, 5.<br><br>Os valores "Ponteiro" e "Escala" não são suportados se ambos:<br>- nenhum objeto de campo de widget de dashboard para *Mostrar* com o valor "Arco de valor" estiver definido;<br>- o parâmetro de [configuração avançada](#advanced-configuration) *Mostrar arco* estiver definido como "Desabilitado".<br><br>Os parâmetros de [configuração avançada](#advanced-configuration) para opções de *Mostrar* não são suportados se nenhum objeto de campo de widget de dashboard com os respectivos valores estiver definido.|
|*Substituir host*|<|1|override_hostid.\_reference|`ABCDE._hostid` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados para hosts;<br>`DASHBOARD._hostid` - defina o [seletor de *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) do dashboard como fonte de dados para hosts.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|

[comment]: # ({/96627dcb-2e17e0ed})

[comment]: # ({7886dec5-1db7caf7})
#### Configuração avançada

Os seguintes parâmetros de configuração avançada são suportados para o widget *Gauge*.

::: noteclassic
O número no nome da propriedade *Thresholds* (por exemplo, thresholds.0.color) faz referência à posição do threshold em uma lista, ordenada em ordem crescente.
No entanto, se os thresholds forem configurados em uma ordem diferente, os valores serão ordenados em ordem crescente após a atualização da configuração do widget no frontend do Zabbix
(por exemplo, `"thresholds.0.threshold":"5"` → `"thresholds.0.threshold":"1"`; `"thresholds.1.threshold":"1"` → `"thresholds.1.threshold": "5"`).
:::

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Ângulo*|0|angle|Valores possíveis: 180 *(padrão)* ou 270.|
|***Descrição***|<|<|<|
|*Descrição*|1|description|Qualquer valor de string, incluindo macros.<br>Macros suportadas: {HOST.\*}, {ITEM.\*}, {INVENTORY.\*}, macros de usuário.<br><br>Padrão: {ITEM.NAME}.|
|*Tamanho*|0|desc_size|Valores possíveis variam de 1-100.<br><br>Padrão: 15.|
|*Posição vertical*|0|desc_v_pos|0 - Superior;<br>1 - *(padrão)* Inferior.|
|*Negrito*|0|desc_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Cor*|1|desc_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|***Valor***|<|<|<|
|*Casas decimais*|0|decimal_places|Valores possíveis variam de 1-10.<br><br>Padrão: 2.|
|*Tamanho*|0|value_size|Valores possíveis variam de 1-100.<br><br>Padrão: 25.|
|*Negrito*|0|value_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Cor*|1|value_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|***Unidades***|<|<|<|
|*Unidades* (checkbox)|0|units_show|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Unidades* (valor)|1|units|Qualquer valor de string.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Unidades* (checkbox) estiver definido como "Habilitado"|
|*Tamanho*|0|units_size|Valores possíveis variam de 1-100.<br><br>Padrão: 25.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Unidades* (checkbox) estiver definido como "Habilitado"|
|*Negrito*|0|units_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Unidades* (checkbox) estiver definido como "Habilitado"|
|*Posição*|0|units_pos|0 - Antes do valor;<br>1 - Acima do valor;<br>2 - *(padrão)* Após o valor;<br>3 - Abaixo do valor.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Unidades* (checkbox) estiver definido como "Habilitado"<br><br>Este parâmetro é ignorado se definido para uma das seguintes [unidades relacionadas ao tempo](/manual/config/items/item#configuration): unixtime, uptime, s.|
|*Cor*|1|units_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|
|***Arco do valor***|<|<|<|
|*Tamanho do arco*|0|value_arc_size|Valores possíveis variam de 1-100.<br><br>Padrão: 20.|
|***Agulha***|<|<|<|
|*Cor*|1|needle_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se um objeto de campo de widget de dashboard para *Mostrar* com o valor "Arco do valor" estiver definido, ou *Mostrar arco* estiver definido como "Habilitado"|
|***Escala***|<|<|<|
|*Mostrar unidades*|0|scale_show_units|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Unidades* (checkbox) estiver definido como "Habilitado" e um objeto de campo de widget de dashboard para *Mostrar* com o valor "Arco do valor" estiver definido, ou *Mostrar arco* estiver definido como "Habilitado"|
|*Tamanho*|0|scale_size|Valores possíveis variam de 1-100.<br><br>Padrão: 15.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se um objeto de campo de widget de dashboard para *Mostrar* com o valor "Arco do valor" estiver definido, ou *Mostrar arco* estiver definido como "Habilitado"|
|*Casas decimais*|0|scale_decimal_places|Valores possíveis variam de 1-10.<br><br>Padrão: 0.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se um objeto de campo de widget de dashboard para *Mostrar* com o valor "Arco do valor" estiver definido, ou *Mostrar arco* estiver definido como "Habilitado"|
|***Thresholds***|<|<|<|
|*Cor*|1|thresholds.0.color|Código de cor hexadecimal (por exemplo, `FF0000`).|
|*Threshold*|1|thresholds.0.threshold|Qualquer valor numérico. [Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados.|
|*Mostrar rótulos*|0|th_show_labels|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Thresholds* estiverem definidos e um objeto de campo de widget de dashboard para *Mostrar* com o valor "Arco do valor" estiver definido ou *Mostrar arco* estiver definido como "Habilitado"|
|*Mostrar arco*|0|th_show_arc|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Thresholds* estiverem definidos|
|*Tamanho do arco*|0|th_arc_size|Valores possíveis variam de 1-100.<br><br>Padrão: 5.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar arco* estiver definido como "Habilitado"|

[comment]: # ({/7886dec5-1db7caf7})

[comment]: # ({abd47a5b-f2849ab5})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do dashboard para o widget *Gauge*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/abd47a5b-f2849ab5})

[comment]: # ({17a49bae-f3687306})
#### Configurando um widget *Gauge*

Configure um widget *Gauge* que exibe o valor do item para o item "44474" (Interface enp0s3: Bits enviados).
Além disso, ajuste visualmente o widget com várias opções avançadas, incluindo limites.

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
                        "type": "gauge",
                        "name": "Gauge",
                        "x": 0,
                        "y": 0,
                        "width": 18,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 4,
                                "name": "itemid.0",
                                "value": 44474
                            },
                            {
                                "type": 1,
                                "name": "min",
                                "value": "100000"
                            },
                            {
                                "type": 1,
                                "name": "max",
                                "value": "1000000"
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
                                "type": 0,
                                "name": "show.4",
                                "value": 4
                            },
                            {
                                "type": 0,
                                "name": "show.5",
                                "value": 5
                            },
                            {
                                "type": 0,
                                "name": "angle",
                                "value": 270
                            },
                            {
                                "type": 0,
                                "name": "desc_size",
                                "value": 10
                            },
                            {
                                "type": 0,
                                "name": "desc_bold",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "decimal_places",
                                "value": 0
                            },
                            {
                                "type": 0,
                                "name": "value_bold",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "units_size",
                                "value": 15
                            },
                            {
                                "type": 0,
                                "name": "units_pos",
                                "value": 3
                            },
                            {
                                "type": 1,
                                "name": "needle_color",
                                "value": "3C3C3C"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.0.color",
                                "value": "FF465C"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.0.threshold",
                                "value": "700000"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.1.color",
                                "value": "FFD54F"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.1.threshold",
                                "value": "500000"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.2.color",
                                "value": "0EC9AC"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.2.threshold",
                                "value": "100000"
                            },
                            {
                                "type": 0,
                                "name": "th_show_labels",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "th_show_arc",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "th_arc_size",
                                "value": 15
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

[comment]: # ({/17a49bae-f3687306})

[comment]: # ({e9d30322-ced660a5})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-ced660a5})
