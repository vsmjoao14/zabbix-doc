[comment]: # ({e3decbd5-6d33dfbd})
# 9 Gráfico

[comment]: # ({/e3decbd5-6d33dfbd})

[comment]: # ({304e7dd1-5c2abed1})
### Descrição

Esses parâmetros e os possíveis valores de propriedade para os respectivos objetos de campo do widget de dashboard permitem configurar o widget [*Gráfico*](/manual/web_interface/frontend_sections/dashboards/widgets/graph) nos métodos `dashboard.create` e `dashboard.update`.

::: noteimportant
As propriedades `fields` do widget não são validadas durante a criação ou atualização de um dashboard.
Isso permite que os usuários modifiquem [widgets internos](/manual/web_interface/frontend_sections/dashboards/widgets) e criem [widgets personalizados](/devel/modules/tutorials/widget), mas também introduz o risco de criar ou atualizar widgets incorretamente.
Para garantir a criação ou atualização bem-sucedida do widget *Gráfico*, consulte o comportamento dos parâmetros descrito nas tabelas abaixo.
:::

[comment]: # ({/304e7dd1-5c2abed1})

[comment]: # ({2ba246f1-75d80010})
### Parâmetros

Os seguintes parâmetros são suportados para o widget *Gráfico*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Intervalo de atualização*|0|rf_rate|0 - Sem atualização;<br>10 - 10 segundos;<br>30 - 30 segundos;<br>60 - *(padrão)* 1 minuto;<br>120 - 2 minutos;<br>600 - 10 minutos;<br>900 - 15 minutos.|
|*Referência*|1|reference|Qualquer valor de string consistindo de 5 caracteres (por exemplo, `ABCDE` ou `JBPNL`). Este valor deve ser único dentro do dashboard ao qual o widget pertence.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório*|

[comment]: # ({/2ba246f1-75d80010})

[comment]: # ({935018e7-9cf31911})
#### Conjunto de dados

Os seguintes parâmetros são suportados para configurar um *Conjunto de dados*.

::: noteclassic
O primeiro número no nome da propriedade (por exemplo, ds.0.hosts.0, ds.0.items.0) representa o conjunto de dados específico, enquanto o segundo número, se presente, representa o host ou item configurado.
:::

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Tipo de conjunto de dados*|<|0|ds.0.dataset_type|0 - Lista de items;<br>1 - *(padrão)* Padrões de items.|
|<|*Items*|4|ds.0.itemids.0|ID do [Item](/manual/api/reference/item/get).<br><br>Ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object), apenas os items configurados no template devem ser definidos.<br><br>Nota: Para configurar múltiplos items, crie um objeto de campo de widget de dashboard para cada item com um número incrementado no nome da propriedade.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Tipo de conjunto de dados* estiver definido como "Lista de items" e *Items (Widget)* não estiver definido|
|^|*Items (Widget)*|1|ds.0.itemids.0.\_reference|Em vez do ID do [Item](/manual/api/reference/item/get):<br>`ABCDE._itemid` - defina um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados para os items.<br><br>Nota: Para configurar múltiplos widgets, crie um objeto de campo de widget de dashboard para cada widget com um número incrementado no nome da propriedade.<br><br>Este parâmetro é suportado desde o Zabbix 7.0.1.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Tipo de conjunto de dados* estiver definido como "Lista de items" e *Items* não estiver definido|
|^|*Cor*|1|ds.0.color.0|Código hexadecimal da cor (por exemplo, `FF0000`).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Tipo de conjunto de dados* estiver definido como "Lista de items"|
|^|*Padrões de host*|1|ds.0.hosts.0|Nome ou padrão do [Host](/manual/api/reference/host/get) (por exemplo, "Zabbix\*").<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Tipo de conjunto de dados* estiver definido como "Padrões de items"<br><br>Este parâmetro não é suportado ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|^|*Padrões de items*|1|ds.0.items.0|Nome ou padrão do [Item](/manual/api/reference/item/get) (por exemplo, "\*: Número de valores processados por segundo").<br><br>Ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object), apenas os padrões para items configurados no template devem ser definidos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se *Tipo de conjunto de dados* estiver definido como "Padrões de items"|
|^|*Cor*|1|ds.0.color|Código hexadecimal da cor (por exemplo, `FF0000`).<br><br>Padrão: `FF465C`.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Tipo de conjunto de dados* estiver definido como "Padrões de items"|
|*Desenhar*|<|0|ds.0.type|0 - *(padrão)* Linha;<br>1 - Pontos;<br>2 - Escada;<br>3 - Barra.|
|*Empilhado*|<|0|ds.0.stacked|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Desenhar* estiver definido como "Linha", "Escada" ou "Barra"|
|*Largura*|<|0|ds.0.width|Os valores possíveis variam de 1-10.<br><br>Padrão: 1.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Desenhar* estiver definido como "Linha" ou "Escada"|
|*Tamanho do ponto*|<|0|ds.0.pointsize|Os valores possíveis variam de 1-10.<br><br>Padrão: 3.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Desenhar* estiver definido como "Pontos"|
|*Transparência*|<|0|ds.0.transparency|Os valores possíveis variam de 1-10.<br><br>Padrão: 5.|
|*Preenchimento*|<|0|ds.0.fill|Os valores possíveis variam de 1-10.<br><br>Padrão: 3.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Desenhar* estiver definido como "Linha" ou "Escada"|
|*Dados ausentes*|<|0|ds.0.missingdatafunc|0 - *(padrão)* Nenhum;<br>1 - Conectado;<br>2 - Tratar como 0;<br>3 - Último conhecido.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Desenhar* estiver definido como "Linha" ou "Escada"|
|*Eixo Y*|<|0|ds.0.axisy|0 - *(padrão)* Esquerda;<br>1 - Direita.|
|*Deslocamento de tempo*|<|1|ds.0.timeshift|String de tempo válida (por exemplo, `3600`, `1h`, etc.).<br>Você pode usar [sufixos de tempo](/manual/appendix/suffixes#time-suffixes). Valores negativos também são permitidos.<br><br>Padrão: `""` (vazio).|
|*Função de agregação*|<|0|ds.0.aggregate_function|0 - *(padrão)* não usado;<br>1 - min;<br>2 - max;<br>3 - avg;<br>4 - count;<br>5 - sum;<br>6 - first;<br>7 - last.|
|*Intervalo de agregação*|<|1|ds.0.aggregate_interval|String de tempo válida (por exemplo, `3600`, `1h`, etc.).<br>Você pode usar [sufixos de tempo](/manual/appendix/suffixes#time-suffixes).<br><br>Padrão: `1h`.|
|*Agregado*|<|0|ds.0.aggregate_grouping|0 - *(padrão)* Cada item;<br>1 - Conjunto de dados.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Função de agregação* estiver definido como "min", "max", "avg", "count", "sum", "first" ou "last"|
|*Aproximação*|<|0|ds.0.approximation|1 - min;<br>2 - *(padrão)* avg;<br>4 - max;<br>7 - all.|
|*Rótulo do conjunto de dados*|<|1|ds.0.data_set_label|Qualquer valor de string.<br><br>Padrão: `""` (vazio).|

[comment]: # ({/935018e7-9cf31911})

[comment]: # ({602a8b7e-1e2d4083})
#### Opções de exibição

Os seguintes parâmetros são suportados para configurar as *Opções de exibição*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Seleção de dados históricos*|<|0|source|0 - *(padrão)* Automático;<br>1 - Histórico;<br>2 - Tendências.|
|*Triggers simples*|<|0|simple_triggers|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Horário de trabalho*|<|0|working_time|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Linha de percentil (esquerda)*|<|<|<|<|
|<|*Status*|0|percentile_left|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Eixo Y* (na configuração do [*Conjunto de dados*](#data-set)) estiver definido como "Esquerda"|
|^|*Valor*|0|percentile_left_value|Os valores possíveis variam de 1-100.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Eixo Y* (na configuração do [*Conjunto de dados*](#data-set)) estiver definido como "Esquerda"|
|*Linha de percentil (direita)*|<|<|<|<|
|<|*Status*|0|percentile_right|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Eixo Y* (na configuração do [*Conjunto de dados*](#data-set)) estiver definido como "Direita"|
|^|*Valor*|0|percentile_right_value|Os valores possíveis variam de 1-100.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Eixo Y* (na configuração do [*Conjunto de dados*](#data-set)) estiver definido como "Direita"|

[comment]: # ({/602a8b7e-1e2d4083})

[comment]: # ({22826b9c-2fc4e743})
#### Período de tempo

Os seguintes parâmetros são suportados para configurar o *Período de tempo*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Período de tempo*|<|1|time_period.\_reference|`DASHBOARD._timeperiod` - define o [seletor *Período de tempo*](/manual/web_interface/time_period_selector) como a fonte de dados;<br>`ABCDE._timeperiod` - define um [widget compatível](/manual/web_interface/frontend_sections/dashboards/widgets#widget-compatibility) (com seu parâmetro *Referência* definido como "`ABCDE`") como a fonte de dados.<br><br>Padrão: `DASHBOARD._timeperiod`<br><br>Alternativamente, você pode definir o período de tempo apenas nos parâmetros *De* e *Até*.|
|<|*De*|1|time_period.from|String de tempo válida na sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.to` estiver definido|
|^|*Até*|1|time_period.to|String de tempo válida na sintaxe absoluta (`YYYY-MM-DD hh:mm:ss`) ou [relativa](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Período de tempo* não estiver definido<br>- *obrigatório* se `time_period.from` estiver definido|

[comment]: # ({/22826b9c-2fc4e743})

[comment]: # ({5b63fcc5-bca60ab8})
#### Eixos

Os seguintes parâmetros são suportados para configurar *Eixos*.

|Parâmetro|[type](/manual/api/reference/dashboard/object#dashboard-widget-field)|name|value|
|-----|-|-----|-------------------|
|*Y Esquerdo*|0|lefty|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Eixo Y* (na configuração do [*Conjunto de dados*](#data-set)) estiver definido como "Esquerdo"|
|*Y Direito*|0|righty|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se o *Eixo Y* (na configuração do [*Conjunto de dados*](#data-set)) estiver definido como "Direito"|
|*Mín*|1|lefty_min|Qualquer valor numérico.<br><br>Padrão: `""` (vazio).|
|^|^|righty_min|^|
|*Máx*|1|lefty_max|Qualquer valor numérico.<br><br>Padrão: `""` (vazio).|
|^|^|righty_max|^|
|*Unidades* (tipo)|0|lefty_units|0 - *(padrão)* Automático;<br>1 - Estático.|
|^|^|righty_units|^|
|*Unidades* (valor)|1|lefty_static_units|Qualquer valor de string.<br><br>Padrão: `""` (vazio).|
|^|^|righty_static_units|^|
|*Eixo X*|0|xaxis|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|

[comment]: # ({/5b63fcc5-bca60ab8})

[comment]: # ({2e88aa73-09de7a04})
#### Legenda

Os seguintes parâmetros são suportados para configurar a *Legenda*.

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Mostrar legenda*|0|legend|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar legenda* estiver definido como "Habilitado"|
|*Exibir min/méd/max*|0|legend_statistic|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar legenda* estiver definido como "Habilitado"|
|*Mostrar função de agregação*|0|legend_aggregation|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar legenda* estiver definido como "Habilitado"|
|*Linhas*|0|legend_lines_mode|0 - *(padrão)* Fixo;<br>1 - Variável.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar legenda* estiver definido como "Habilitado"|
|*Número de linhas/*<br>*Número máximo de linhas*|0|legend_lines|Os valores possíveis variam de 1 a 10.<br><br>Padrão: 1.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar legenda* estiver definido como "Habilitado"|
|*Número de colunas*|0|legend_columns|Os valores possíveis variam de 1 a 4.<br><br>Padrão: 4.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *suportado* se *Mostrar legenda* estiver definido como "Habilitado" e *Exibir min/méd/max* estiver definido como "Desabilitado"|

[comment]: # ({/2e88aa73-09de7a04})

[comment]: # ({52e2b2be-82002e68})
#### Problemas

Os seguintes parâmetros são suportados para configurar *Problemas*.

|Parâmetro|<|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-|--------|--|--------|-------------------------------|
|*Mostrar problemas*|<|0|show_problems|0 - *(padrão)* Desabilitado;<br>1 - Habilitado.|
|*Apenas itens selecionados*|<|0|graph_item_problems|0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|*Hosts de problema*|<|1|problemhosts.0|Nome do [host](/manual/api/reference/host/get).<br><br>Nota: O número no nome da propriedade faz referência ao host configurado.<br>Para configurar vários hosts, crie um objeto de campo de widget de dashboard para cada host com um número incrementado no nome da propriedade.<br><br>Este parâmetro não é suportado se estiver configurando o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object).|
|*Gravidade*|<|0|severities.0|0 - Não classificado;<br>1 - Informação;<br>2 - Aviso;<br>3 - Médio;<br>4 - Alto;<br>5 - Desastre.<br><br>Padrão: vazio (todos habilitados).<br><br>Nota: Para configurar vários valores, crie um objeto de campo de widget de dashboard para cada valor com um número incrementado no nome da propriedade.|
|*Problema*|<|1|problem_name|[Nome do evento](/manual/config/triggers/trigger#configuration) do problema (não diferencia maiúsculas de minúsculas, nome completo ou parte dele).|
|*Tags de problema*|<|<|<|<|
|<|*Tipo de avaliação*|0|evaltype|0 - *(padrão)* E/Ou;<br>2 - Ou.|
|^|*Nome da tag*|1|tags.0.tag|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de problema*|
|^|*Operador*|0|tags.0.operator|0 - Contém;<br>1 - Igual;<br>2 - Não contém;<br>3 - Diferente;<br>4 - Existe;<br>5 - Não existe.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de problema*|
|^|*Valor da tag*|1|tags.0.value|Qualquer valor de string.<br><br>Nota: O número no nome da propriedade faz referência à ordem da tag na lista de avaliação de tags.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Tags de problema*|

[comment]: # ({/52e2b2be-82002e68})

[comment]: # ({a3b45613-4097ae32})
#### Substituições

Os seguintes parâmetros são suportados para configurar *Substituições*.

::: noteclassic
O primeiro número no nome da propriedade (por exemplo, or.0.hosts.0, or.0.items.0) representa o conjunto de dados específico, enquanto o segundo número, se presente, representa o host ou item configurado.
:::

|Parâmetro|[tipo](/manual/api/reference/dashboard/object#dashboard-widget-field)|nome|valor|
|-----|-|-----|-------------------|
|*Padrões de host*|1|or.0.hosts.0|Nome ou padrão do [host](/manual/api/reference/host/get) (por exemplo, `Zabbix*`).<br><br>Este parâmetro não é suportado se o widget estiver sendo configurado em um [dashboard de template](/manual/api/reference/templatedashboard/object).<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Substituições*|
|*Padrões de item*|1|or.0.items.0|Nome ou padrão do [item](/manual/api/reference/item/get) (por exemplo, `*: Number of processed *values per second`).<br>Ao configurar o widget em um [dashboard de template](/manual/api/reference/templatedashboard/object), apenas os padrões para os itens configurados no template devem ser definidos.<br><br>[Comportamento do parâmetro](/manual/api/reference_commentary#parameter-behavior):<br>- *obrigatório* se estiver configurando *Substituições*|
|*Cor base*|1|or.0.color|Código de cor hexadecimal (por exemplo, `FF0000`).|
|*Largura*|0|or.0.width|Os valores possíveis variam de 1-10.|
|*Desenhar*|0|or.0.type|0 - Linha;<br>1 - Pontos;<br>2 - Degrau;<br>3 - Barra.|
|*Transparência*|0|or.0.transparency|Os valores possíveis variam de 1-10.|
|*Preenchimento*|0|or.0.fill|Os valores possíveis variam de 1-10.|
|*Tamanho do ponto*|0|or.0.pointsize|Os valores possíveis variam de 1-10.|
|*Dados ausentes*|0|or.0.missingdatafunc|0 - Nenhum;<br>1 - Conectado;<br>2 - Tratar como 0;<br>3 - Último conhecido.|
|*Eixo Y*|0|or.0.axisy|0 - Esquerda;<br>1 - Direita.|
|*Deslocamento de tempo*|1|or.0.timeshift|String de tempo válida (por exemplo, `3600`, `1h`, etc.).<br>Você pode usar [sufixos de tempo](/manual/appendix/suffixes#time-suffixes). Valores negativos são permitidos.|

[comment]: # ({/a3b45613-4097ae32})

[comment]: # ({0d773487-5887cb51})
### Exemplos

Os exemplos a seguir têm como objetivo apenas descrever a configuração dos objetos de campo do widget do dashboard para o widget *Gráfico*.
Para obter mais informações sobre como configurar um dashboard, consulte [`dashboard.create`](/manual/api/reference/dashboard/create).

[comment]: # ({/0d773487-5887cb51})

[comment]: # ({b9550fd9-102e83b4})
#### Configurando um widget *Graph*

Configure um widget *Graph* da seguinte forma:

-   2 conjuntos de dados para um total de 9 items em 1 host.
-   O primeiro conjunto de dados é do tipo "Item list" e consiste em 3 items que são representados por linhas com cores diferentes, mas com a mesma largura, transparência e preenchimento.
-   O segundo conjunto de dados é do tipo "Item patterns", consiste em 6 items, possui uma agregação configurada e é representado por uma linha com cor, largura, transparência e preenchimento personalizados.
-   O segundo conjunto de dados também possui um rótulo de conjunto de dados personalizado.
-   Os dados no gráfico são exibidos para um período de tempo das últimas 3 horas.
-   Os problemas no gráfico são exibidos apenas para os items configurados.
-   O gráfico possui dois eixos Y, dos quais o eixo Y direito exibe valores apenas para o segundo conjunto de dados.
-   A legenda do gráfico exibe os items configurados em 4 linhas, bem como os valores mínimo, máximo e médio dos conjuntos de dados.

[Request](/manual/api#performing-requests):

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
                        "type": "svggraph",
                        "name": "Graph",
                        "x": 0,
                        "y": 0,
                        "width": 36,
                        "height": 5,
                        "view_mode": 0,
                        "fields": [
                            {
                                "type": 0,
                                "name": "ds.0.dataset_type",
                                "value": 0
                            },
                            {
                                "type": 4,
                                "name": "ds.0.itemids.0",
                                "value": 23264
                            },
                            {
                                "type": 1,
                                "name": "ds.0.color.0",
                                "value": "FF0000"
                            },
                            {
                                "type": 4,
                                "name": "ds.0.itemids.1",
                                "value": 23269
                            },
                            {
                                "type": 1,
                                "name": "ds.0.color.1",
                                "value": "BF00FF"
                            },
                            {
                                "type": 4,
                                "name": "ds.0.itemids.2",
                                "value": 23257
                            },
                            {
                                "type": 1,
                                "name": "ds.0.color.2",
                                "value": "0040FF"
                            },
                            {
                                "type": 0,
                                "name": "ds.0.width",
                                "value": 3
                            },
                            {
                                "type": 0,
                                "name": "ds.0.transparency",
                                "value": 3
                            },
                            {
                                "type": 0,
                                "name": "ds.0.fill",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "ds.1.hosts.0",
                                "value": "Zabbix server"
                            },
                            {
                                "type": 1,
                                "name": "ds.1.items.0",
                                "value": "*: Number of processed *values per second"
                            },
                            {
                                "type": 1,
                                "name": "ds.1.color",
                                "value": "000000"
                            },
                            {
                                "type": 0,
                                "name": "ds.1.transparency",
                                "value": 0
                            },
                            {
                                "type": 0,
                                "name": "ds.1.fill",
                                "value": 0
                            },
                            {
                                "type": 0,
                                "name": "ds.1.axisy",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "ds.1.aggregate_function",
                                "value": 3
                            },
                            {
                                "type": 1,
                                "name": "ds.1.aggregate_interval",
                                "value": "1m"
                            },
                            {
                                "type": 0,
                                "name": "ds.1.aggregate_grouping",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "ds.1.data_set_label",
                                "value": "Number of processed values per second"
                            },
                            {
                                "type": 0,
                                "name": "graph_time",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "time_period.from",
                                "value": "now-3h"
                            },
                            {
                                "type": 1,
                                "name": "time_period.to",
                                "value": "now"
                            },
                            {
                                "type": 0,
                                "name": "legend_statistic",
                                "value": 1
                            },
                            {
                                "type": 0,
                                "name": "legend_lines",
                                "value": 4
                            },
                            {
                                "type": 0,
                                "name": "show_problems",
                                "value": 1
                            },
                            {
                                "type": 1,
                                "name": "reference",
                                "value": "YZABC"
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

[comment]: # ({/b9550fd9-102e83b4})

[comment]: # ({e9d30322-3c27dd53})
### Veja também

-   [Campo do widget do dashboard](/manual/api/reference/dashboard/object#dashboard-widget-field)
-   [`dashboard.create`](/manual/api/reference/dashboard/create)
-   [`dashboard.update`](/manual/api/reference/dashboard/update)

[comment]: # ({/e9d30322-3c27dd53})
