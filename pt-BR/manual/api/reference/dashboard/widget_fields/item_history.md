[comment]: # ({4e11e4b7-bbb6540e})
# 15 Histórico de item

[comment]: # ({/4e11e4b7-bbb6540e})

[comment]: # ({6868fb39-b916bac0})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*Histórico do item*](/manual/web_interface/frontend_sections/dashboards/widgets/item_history) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Histórico do item*, consulte o comportamento dos parâmetros descrito nas tabelas abaixo.
:::

[comment]: # ({/6868fb39-b916bac0})

[comment]: # ({4e991867-4dc66e0f})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Histórico do item*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Layout*|0|layout|0 - *(padrão)* Horizontal;<br>1 - Vertical.|
|*Colunas* (veja [abaixo](#columns))|<|<|<|
|*Exibir linhas*|0|show_lines|Os valores possíveis variam de 1 a 100.<br><br>Padrão: 25.|
|*Substituir host*|1|override_hostid.\_reference|`ABCDE._hostid` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados para hosts;<br>`DASHBOARD._hostid` - define o [seletor *Host*](/manual/web_interface/frontend_sections/dashboards/widgets#override-host) do dashboard como fonte de dados para hosts.<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Configuração avançada* (veja [abaixo](#advanced-configuration))|<|<|<|
|*Referência*|1|reference|Qualquer valor de string composto por 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser exclusivo dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/4e991867-4dc66e0f})

[comment]: # ({6712317d-9e83d9fa})
#### Colunas

As colunas têm parâmetros comuns e parâmetros adicionais dependendo da configuração do parâmetro *Item*.

::: noteclassic
Para todos os parâmetros relacionados às colunas, o número no nome da propriedade (por exemplo, columns.0.name) refere-se a uma coluna para a qual o parâmetro está configurado.
:::

[comment]: # ({/6712317d-9e83d9fa})

[comment]: # ({09315a94-9d1d7a63})
Os seguintes parâmetros são suportados para todas as colunas.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Nome*|1|columns.0.name|Qualquer valor de string.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|*Item*|4|columns.0.itemid|ID do [item](/manual/api/reference/item/get).<br><br>Ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object), apenas os itens configurados no template devem ser definidos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|
|*Cor base*|1|columns.0.base_color|Código de cor hexadecimal (por exemplo, `FF0000`).<br><br>Padrão: `""` (vazio).|

[comment]: # ({/09315a94-9d1d7a63})

[comment]: # ({ee33d689-af9419a3})
Os seguintes parâmetros de coluna são suportados se o *Item* configurado for um item do tipo numérico.

|Parâmetro|<|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-|--------|--|--------|-------------------------------|
|*Exibição*|<|0|columns.0.display|1 - *(padrão)* Como está;<br>2 - Barra;<br>3 - Indicadores.|
|*Mínimo*|<|1|columns.0.min|Qualquer valor numérico.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Exibição* estiver definido como "Barra" ou "Indicadores"|
|*Máximo*|<|1|columns.0.max|Qualquer valor numérico.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Exibição* estiver definido como "Barra" ou "Indicadores"|
|*Limiares*|<|<|<|<|
|<|*Cor*|1|columns.0.thresholds.0.color|Código de cor hexadecimal (por exemplo, `FF0000`).|
|^|*Limiar*|1|columns.0.thresholds.0.threshold|Qualquer valor numérico. [Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados.|
|*Dados históricos*|<|0|columns.0.history|0 - *(padrão)* Automático;<br>1 - Histórico;<br>2 - Tendências.|

[comment]: # ({/ee33d689-af9419a3})

[comment]: # ({611b22e9-a76717c9})
Os seguintes parâmetros de coluna são suportados se o *Item* configurado for um item do tipo caractere, texto ou log.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Destaques*|<|<|<|<|
|<|*Destaque*|1|columns.0.highlights.0.color|Código de cor hexadecimal (por exemplo, `FF0000`).|
|^|*Limite*|1|columns.0.highlights.0.pattern|Qualquer expressão regular.|
|*Exibição*|<|0|columns.0.display|1 - *(padrão)* Como está;<br>4 - HTML;<br>5 - Linha única.|
|<|*Linha única*|0|columns.0.max_length|Os valores possíveis variam de 1-500.<br><br>Padrão: 100.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Exibição* estiver definida como "Linha única"|
|*Usar fonte monoespaçada*|<|0|columns.0.monospace_font|0 - *(padrão)* Usar fonte padrão;<br>1 - Usar fonte monoespaçada.|
|*Exibir hora local*|<|0|columns.0.local_time|0 - *(padrão)* Exibir timestamp;<br>1 - Exibir hora local.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Item* estiver definido como item do tipo log e *Exibir timestamp* estiver definido como "Habilitado"|

[comment]: # ({/611b22e9-a76717c9})

[comment]: # ({1708ffad-a0f10af9})
Os seguintes parâmetros de coluna são suportados se o *Item* configurado for um item do tipo binário.

|Parâmetro|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-----|-|-----|-------------------|
|*Mostrar miniatura*|1|columns.0.show_thumbnail|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|

[comment]: # ({/1708ffad-a0f10af9})

[comment]: # ({61d768a0-e71bd19e})
#### Configuração avançada

Os seguintes parâmetros de configuração avançada são suportados para o widget *Histórico do item*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Novos valores*|<|0|sortorder|0 - *(padrão)* Topo;<br>1 - Fundo.|
|*Mostrar timestamp*|<|0|show_timestamp|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Mostrar cabeçalho da coluna*|<|0|show_column_header|0 - Desligado;<br>1 - Horizontal;<br>2 - *(padrão)* Vertical.|
|*Período de tempo*|<|1|time_period.\_reference|`DASHBOARD._timeperiod` - define o [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) como fonte de dados;<br>`ABCDE._timeperiod` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como fonte de dados.<br><br>Padrão: `DASHBOARD._timeperiod`<br><br>Alternativamente, você pode definir o período de tempo apenas nos parâmetros *De* e *Até*.|
|<|*De*|1|time_period.from|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.to` estiver definido|
|^|*Até*|1|time_period.to|String de tempo válida em sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.from` estiver definido|

[comment]: # ({/61d768a0-e71bd19e})

[comment]: # ({58b1f238-3c8c1e01})
### Exemplos

Os seguintes exemplos têm como objetivo descrever apenas a configuração dos objetos de campo do widget do painel para o widget *Histórico de item*.
Para mais informações sobre como configurar um painel, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/58b1f238-3c8c1e01})

[comment]: # ({01c41856-c7d6dbca})
#### Configurando um widget *Histórico de item*

Configure um widget *Histórico de item* que exibe os dados mais recentes para dois itens numéricos "42269" e "42270".
Além disso, configure as colunas dos itens para serem exibidas verticalmente, com os nomes das colunas exibidos horizontalmente; limite a exibição a 15 linhas de dados e inclua uma coluna de data/hora separada.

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
                        "type": "itemhistory",
                        "name": "Item history",
                        "x": "0",
                        "y": "0",
                        "width": "18",
                        "height": "6",
                        "view_mode": "0",
                        "fields": [
                            {
                                "type": "0",
                                "name": "layout",
                                "value": "1"
                            },
                            {
                                "type": "1",
                                "name": "columns.0.name",
                                "value": "CPU utilization"
                            },
                            {
                                "type": "4",
                                "name": "columns.0.itemid",
                                "value": "42269"
                            },
                            {
                                "type": "1",
                                "name": "columns.1.name",
                                "value": "Memory utilization"
                            },
                            {
                                "type": "4",
                                "name": "columns.1.itemid",
                                "value": "42270"
                            },
                            {
                                "type": "0",
                                "name": "show_lines",
                                "value": "15"
                            },
                            {
                                "type": "0",
                                "name": "show_timestamp",
                                "value": "1"
                            },
                            {
                                "type": "0",
                                "name": "show_column_header",
                                "value": "1"
                            },
                            {
                                "type": "1",
                                "name": "reference",
                                "value": "KIVKD"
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

[comment]: # ({/01c41856-c7d6dbca})

[comment]: # ({e9d30322-d8c32fe2})
### Veja também

-    [Campo do widget do painel](/manual/api/reference/dashboard/object#dashboard-widget-field)
-    [`dashboard.create`](/manual/api/reference/dashboard/create)
-    [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-d8c32fe2})
