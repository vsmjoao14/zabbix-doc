[comment]: # ({d8592bb6-70237fe9})
# 12 Colmeia

[comment]: # ({/d8592bb6-70237fe9})

[comment]: # ({19fe6913-24cd2015})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget do dashboard permitem configurar o widget [*Honeycomb*](/manual/web_interface/frontend_sections/dashboards/widgets/honeycomb) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Honeycomb*, consulte o comportamento dos parâmetros descritos nas tabelas abaixo.
:::

[comment]: # ({/19fe6913-24cd2015})

[comment]: # ({03089a26-7a40ed57})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Honeycomb*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Intervalo de atualização*|<|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Grupos de hosts*|<|2|groupids.0|ID do [Grupo de hosts](/manual/api/reference/hostgroup/get).<br><br>Nota: Para configurar múltiplos grupos de hosts, crie um objeto de campo de widget de dashboard para cada grupo de hosts com um número incrementado no nome da propriedade.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|<|*Grupos de hosts (Widget)*|1|groupids.\_reference|Em vez do ID do [Grupo de hosts](/manual/api/reference/hostgroup/get):<br>`ABCDE._hostgroupids` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para grupos de hosts.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Hosts*|<|3|hostids.0|ID do [Host](/manual/api/reference/host/get).<br><br>Nota: Para configurar múltiplos hosts, crie um objeto de campo de widget de dashboard para cada host com um número incrementado no nome da propriedade. Para múltiplos hosts, o parâmetro *Grupos de hosts* deve não estar configurado ou estar configurado com pelo menos um grupo de hosts ao qual os hosts configurados pertencem.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|<|*Hosts (Widget/Dashboard)*|1|hostids.\_reference|Em vez do ID do [Host](/manual/api/reference/host/get):<br>`DASHBOARD.hostids` - defina o [seletor *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) como a fonte de dados para hosts;<br>`ABCDE._hostids` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para hosts.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Tags de host*|<|<|<|<|
|<|*Tipo de avaliação*|0|evaltype_host|0 - *(padrão)* E/Ou;<br>2 - Ou.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|^|*Nome da tag*|1|host_tags.0.tag|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de host*<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|^|*Operador*|0|host_tags.0.operator|0 - Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Diferente;<br>4 - Existe;<br>5 - Não existe.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de host*<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|^|*Valor da tag*|1|host_tags.0.value|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de host*<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Padrões de item*|<|1|items.0|Nome ou padrão do [Item](/manual/api/reference/item/get).<br><br>Nota: Para configurar múltiplos padrões de item, crie um objeto de campo de widget de dashboard para cada padrão de item com um número incrementado no nome da propriedade.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|*Tags de item*|<|<|<|<|
|<|*Tipo de avaliação*|0|evaltype_item|0 - *(padrão)* E/Ou;<br>2 - Ou.|
|^|*Nome da tag*|1|item_tags.0.tag|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de item*|
|^|*Operador*|0|item_tags.0.operator|0 - Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Diferente;<br>4 - Existe;<br>5 - Não existe.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de item*|
|^|*Valor da tag*|1|item_tags.0.value|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de item*|
|*Mostrar hosts em manutenção*|<|0|maintenance|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Mostrar*|<|0|show.0|1 - Rótulo primário;<br>2 - Rótulo secundário.<br><br>Nota: Para configurar múltiplos valores, crie um objeto de campo de widget de dashboard para cada valor com um número incrementado no nome da propriedade.<br><br>Padrão: 1, 2.|
|*Referência*|<|1|reference|Qualquer valor de string composto por 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser único dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/03089a26-7a40ed57})

[comment]: # ({57afca55-d25c8205})
#### Configuração avançada

Os seguintes parâmetros de configuração avançada são suportados para o widget *Honeycomb*.

::: noteclassic
O número no nome da propriedade *Thresholds* (por exemplo, thresholds.0.color) faz referência à posição do limiar em uma lista, ordenada em ordem crescente.
No entanto, se os limiares forem configurados em uma ordem diferente, os valores serão classificados em ordem crescente após a atualização da configuração do widget no frontend do Zabbix
(por exemplo, `"thresholds.0.threshold":"5"` → `"thresholds.0.threshold":"1"`; `"thresholds.1.threshold":"1"` → `"thresholds.1.threshold": "5"`).
:::

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|***Rótulo principal***|<|<|<|
|*Tipo*|0|primary_label_type|0 - *(padrão)* Texto;<br>1 - Valor.|
|*Texto*|1|primary_label|Qualquer valor de string, incluindo macros.<br>Macros suportadas: {HOST.\*}, {ITEM.\*}, {INVENTORY.\*}, macros de usuário.<br><br>Padrão: {HOST.NAME}<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Texto"|
|*Casas decimais*|0|primary_label_decimal_places|Os valores possíveis variam de 0-6.<br><br>Padrão: 2.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor"|
|*Tamanho* (tipo)|0|primary_label_size_type|0 - *(padrão)* Automático;<br>1 - Personalizado.|
|*Tamanho*|0|primary_label_size|Os valores possíveis variam de 1-100.<br><br>Padrão: 20.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tamanho* (tipo) estiver definido como "Personalizado"|
|*Negrito*|0|primary_label_bold|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Cor*|1|primary_label_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: baseado no `theme` do [objeto Settings](/manual/api/reference/settings/object#settings) e [objeto User](/manual/api/reference/user/object#user):<br>`1F2C33` para "blue-theme" ou "hc-light";<br>`EEEEEE` para "dark-theme" ou "hc-dark".|
|*Unidades* (checkbox)|0|primary_label_units_show|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor"|
|*Unidades* (valor)|1|primary_label_units|Qualquer valor de string.<br><br>`""` (vazio)<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor" e *Unidades* (checkbox) estiver definido como "Habilitado"|
|*Posição*|0|primary_label_units_pos|0 - Antes do valor;<br>1 - *(padrão)* Após o valor.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor" e *Unidades* (checkbox) estiver definido como "Habilitado"<br><br>Este parâmetro é ignorado se definido como uma das seguintes [unidades relacionadas ao tempo](/manual/config/items/item#configuration): unixtime, uptime, s.|
|***Rótulo secundário***|<|<|<|
|*Tipo*|0|secondary_label_type|0 - Texto;<br>1 - *(padrão)* Valor.|
|*Texto*|1|secondary_label|Qualquer valor de string, incluindo macros.<br>Macros suportadas: {HOST.\*}, {ITEM.\*}, {INVENTORY.\*}, macros de usuário.<br><br>Padrão: {{ITEM.LASTVALUE}.fmtnum(2)}<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Texto"|
|*Casas decimais*|0|secondary_label_decimal_places|Os valores possíveis variam de 0-6.<br><br>Padrão: 2.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor"|
|*Tamanho* (tipo)|0|secondary_label_size_type|0 - *(padrão)* Automático;<br>1 - Personalizado.|
|*Tamanho*|0|secondary_label_size|Os valores possíveis variam de 1-100.<br><br>Padrão: 30.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tamanho* (tipo) estiver definido como "Personalizado"|
|*Negrito*|0|secondary_label_bold|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Cor*|1|secondary_label_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: baseado no `theme` do [objeto Settings](/manual/api/reference/settings/object#settings) e [objeto User](/manual/api/reference/user/object#user):<br>`1F2C33` para "blue-theme" ou "hc-light";<br>`EEEEEE` para "dark-theme" ou "hc-dark".|
|*Unidades* (checkbox)|0|secondary_label_units_show|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor"|
|*Unidades* (valor)|1|secondary_label_units|Qualquer valor de string.<br><br>`""` (vazio)<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor" e *Unidades* (checkbox) estiver definido como "Habilitado"|
|*Posição*|0|secondary_label_position|0 - Antes do valor;<br>1 - *(padrão)* Após o valor.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo* estiver definido como "Valor" e *Unidades* (checkbox) estiver definido como "Habilitado"<br><br>Este parâmetro é ignorado se definido como uma das seguintes [unidades relacionadas ao tempo](/manual/config/items/item#configuration): unixtime, uptime, s.|
|***Cor de fundo***|<|<|<|
|*Cor de fundo*|1|bg_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: baseado no `theme` do [objeto Settings](/manual/api/reference/settings/object#settings) e [objeto User](/manual/api/reference/user/object#user):<br>`D9E7ED` para "blue-theme";<br>`3D5059` para "dark-theme";<br>`AAD7E9` para "hc-light";<br>`335463` para "hc-dark".|
|***Limiar***|<|<|<|
|*Interpolação de cor*|0|interpolation|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Cor*|1|thresholds.0.color|Código de cor hexadecimal (por exemplo, `FF0000`).|
|*Limiar*|1|thresholds.0.threshold|Qualquer valor numérico. [Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados.|

[comment]: # ({/57afca55-d25c8205})

[comment]: # ({05e301d7-c6f49883})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do painel para o widget *Honeycomb*.
Para obter mais informações sobre como configurar um painel, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/05e301d7-c6f49883})

[comment]: # ({18033898-0cace4a6})
#### Configurando um widget *Honeycomb*

Configure um widget *Honeycomb* que exibe a utilização dos processos do Zabbix server.
Além disso, altere o rótulo primário das células do honeycomb e ajuste visualmente o widget com limites.

[Requisição](/manual/api#performing-requests):

```json
{
    "jsonrpc": "2.0",
    "method": "dashboard.create",
    "params": {
        "name": "My dashboard",
        "display_period": "30",
        "auto_start": "1",
        "pages": [
            {
                "widgets": [
                    {
                        "type": "honeycomb",
                        "name": "Honeycomb",
                        "x": "0",
                        "y": "0",
                        "width": "24",
                        "height": "5",
                        "view_mode": "0",
                        "fields": [
                            {
                                "type": 2,
                                "name": "groupids.0",
                                "value": 4
                            },
                            {
                                "type": 3,
                                "name": "hostids.0",
                                "value": 10084
                            },
                            {
                                "type": 1,
                                "name": "items.0",
                                "value": "Zabbix server: Utilization*"
                            },
                            {
                                "type": 1,
                                "name": "primary_label",
                                "value": "{ITEM.NAME}"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.0.color",
                                "value": "0EC9AC"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.0.threshold",
                                "value": "0"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.1.color",
                                "value": "FFD54F"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.1.threshold",
                                "value": "70"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.2.color",
                                "value": "FF465C"
                            },
                            {
                                "type": 1,
                                "name": "thresholds.2.threshold",
                                "value": "90"
                            },
                            {
                                "type": 1,
                                "name": "reference",
                                "value": "KSTMQ"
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

[comment]: # ({/18033898-0cace4a6})

[comment]: # ({e9d30322-b52eec61})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-b52eec61})
