[comment]: # ({41272003-dfa1aefb})
# 22 Problemas

[comment]: # ({/41272003-dfa1aefb})

[comment]: # ({205f6423-c733131f})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*Problemas*](/manual/web_interface/frontend_sections/dashboards/widgets/problems) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Problemas*, consulte o comportamento do parâmetro descrito nas tabelas abaixo.
:::

[comment]: # ({/205f6423-c733131f})

[comment]: # ({cc71f4cc-07abd3fb})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Problemas*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Intervalo de atualização*|<|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Mostrar*|<|0|show|1 - *(padrão)* Problemas recentes;<br>2 - Histórico;<br>3 - Problemas.|
|*Grupos de hosts*|<|2|groupids.0|ID do [Grupo de hosts](/manual/api/reference/hostgroup/get).<br><br>Nota: Para configurar múltiplos grupos de hosts, crie um objeto de campo de widget de dashboard para cada grupo de hosts com um número incrementado no nome da propriedade.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|<|*Grupos de hosts (Widget)*|1|groupids.\_reference|Em vez do ID do [Grupo de hosts](/manual/api/reference/hostgroup/get):<br>`ABCDE._hostgroupids` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para grupos de hosts.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Excluir grupos de hosts*|<|2|exclude_groupids.0|ID do [Grupo de hosts](/manual/api/reference/hostgroup/get).<br><br>Nota: Para excluir múltiplos grupos de hosts, crie um objeto de campo de widget de dashboard para cada grupo de hosts com um número incrementado no nome da propriedade.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Hosts*|<|3|hostids.0|ID do [Host](/manual/api/reference/host/get).<br><br>Nota: Para configurar múltiplos hosts, crie um objeto de campo de widget de dashboard para cada host com um número incrementado no nome da propriedade. Para múltiplos hosts, o parâmetro *Grupos de hosts* deve não estar configurado ou estar configurado com pelo menos um grupo de hosts ao qual os hosts configurados pertencem.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|<|*Hosts (Widget/Dashboard)*|1|hostids.\_reference|Em vez do ID do [Host](/manual/api/reference/host/get):<br>`DASHBOARD.hostids` - defina o [seletor *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) como a fonte de dados para hosts;<br>`ABCDE._hostids` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para hosts.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Problema*|<|1|problem|[Nome do evento](/manual/config/triggers/trigger#configuration) do problema (não diferencia maiúsculas de minúsculas, nome completo ou parte dele).|
|*Gravidade*|<|0|severities.0|0 - Não classificado;<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.<br><br>Padrão: vazio (todos habilitados).<br><br>Nota: Para configurar múltiplos valores, crie um objeto de campo de widget de dashboard para cada valor com um número incrementado no nome da propriedade.|
|*Tags do problema*|<|<|<|<|
|<|*Tipo de avaliação*|0|evaltype|0 - *(padrão)* E/Ou;<br>2 - Ou.|
|^|*Nome da tag*|1|tags.0.tag|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags do problema*|
|^|*Operador*|0|tags.0.operator|0 - Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Não é igual;<br>4 - Existe;<br>5 - Não existe.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags do problema*|
|^|*Valor da tag*|1|tags.0.value|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags do problema*|
|*Mostrar tags*|<|0|show_tags|0 - *(padrão)* Nenhuma;<br>1 - 1;<br>2 - 2;<br>3 - 3.|
|*Nome da tag* (formato)|<|0|tag_name_format|0 - *(padrão)* Completo;<br>1 - Abreviado;<br>2 - Nenhum.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar tags* estiver definido como "1", "2" ou "3"|
|*Prioridade de exibição da tag*|<|1|tag_priority|Lista de tags separadas por vírgula.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar tags* estiver definido como "1", "2" ou "3"|
|*Mostrar dados operacionais*|<|0|show_opdata|0 - *(padrão)* Nenhum;<br>1 - Separadamente;<br>2 - Com o nome do problema.|
|*Mostrar problemas suprimidos*|<|0|show_suppressed|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Status de reconhecimento*|<|0|acknowledgement_status|0 - *(padrão)* todos;<br>1 - Não reconhecido; <br>2 - Reconhecido.|
|*Por mim*|<|0|acknowledged_by_me|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Ordenar entradas por*|<|0|sort_triggers|1 - Gravidade (decrescente);<br>2 - Host (crescente);<br>3 - Hora (crescente);<br>4 - *(padrão)* Hora (decrescente);<br>13 - Gravidade (crescente);<br>14 - Host (decrescente);<br>15 - Problema (crescente);<br>16 - Problema (decrescente).<br><br>Para todos os valores, exceto "Hora (decrescente)" e "Hora (crescente)", o parâmetro *Mostrar linha do tempo* deve ser definido como "Desabilitado".<br><br>Os valores "Host (crescente)" e "Host (decrescente)" não são suportados se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Mostrar linha do tempo*|<|0|show_timeline|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Ordenar entradas por* estiver definido como "Hora (decrescente)" ou "Hora (crescente)"|
|*Destacar linha inteira*|<|0|highlight_row|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>Este parâmetro não é suportado nos temas de alto contraste.<br><br>Esta opção é suportada desde o Zabbix 7.0.19.|
|*Mostrar linhas*|<|0|show_lines|Os valores possíveis variam de 1-100.<br><br>Padrão: 25.|
|*Referência*|<|1|reference|Qualquer valor de string consistindo de 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser exclusivo dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/cc71f4cc-07abd3fb})

[comment]: # ({8a68f84b-c49bef65})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget de dashboard para o widget *Problemas*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/8a68f84b-c49bef65})

[comment]: # ({253704d3-1317b036})
#### Configurando um widget *Problems*

Configure um widget *Problems* que exiba problemas para o grupo de hosts "4" que satisfaçam as seguintes condições:

-   Problemas que tenham uma tag com o nome "scope" que contenha os valores "performance" ou "availability", ou "capacity".
-   Problemas que tenham as seguintes severidades: "Warning", "Average", "High", "Disaster".

Além disso, configure o widget para mostrar tags e dados operacionais.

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
                        "name": "Problems",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 2,
                                "name": "groupids.0",
                                "value": 4
                            },
                            {
                                "type": 1,
                                "name": "tags.0.tag",
                                "value": "scope"
                            },
                            {
                                "type": 0,
                                "name": "tags.0.operator",
                                "value": 0
                            },
                            {
                                "type": 1,
                                "name": "tags.0.value",
                                "value": "performance"
                            },
                            {
                                "type": 1,
                                "name": "tags.1.tag",
                                "value": "scope"
                            },
                            {
                                "type": 0,
                                "name": "tags.1.operator",
                                "value": 0
                            },
                            {
                                "type": 1,
                                "name": "tags.1.value",
                                "value": "availability"
                            },
                            {
                                "type": 1,
                                "name": "tags.2.tag",
                                "value": "scope"
                            },
                            {
                                "type": 0,
                                "name": "tags.2.operator",
                                "value": 0
                            },
                            {
                                "type": 1,
                                "name": "tags.2.value",
                                "value": "capacity"
                            },
                            {
                                "type": 0,
                                "name": "severities.0",
                                "value": 2
                            },
                            {
                                "type": 0,
                                "name": "severities.1",
                                "value": 3
                            },
                            {
                                "type": 0,
                                "name": "severities.2",
                                "value": 4
                            },
                            {
                                "type": 0,
                                "name": "severities.3",
                                "value": 5
                            },
                            {
                                "type": 0,
                                "name": "show_tags",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "show_opdata",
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

[comment]: # ({/253704d3-1317b036})

[comment]: # ({e9d30322-a778f187})
### Veja também

-   [Campo de widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-a778f187})
