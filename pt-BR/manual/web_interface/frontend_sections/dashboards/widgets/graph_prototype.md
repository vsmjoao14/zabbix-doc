[comment]: # ({09f5b760-9ee1626a})
# 11 Protótipo de gráfico

[comment]: # ({/09f5b760-9ee1626a})

[comment]: # ({0640480e-8c5a70cd})
#### Visão geral

No widget de protótipo de gráfico, você pode exibir uma grade de gráficos criados a partir de um protótipo de gráfico ou de um protótipo de item por descoberta de baixo nível.

[comment]: # ({/0640480e-8c5a70cd})

[comment]: # ({ca542e79-59ea4161})
#### Configuração

Para configurar, selecione *Protótipo de gráfico* como tipo de widget:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/graph_prototype.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Origem*|Selecione a origem dos gráficos: **Protótipo de gráfico** ou **Protótipo de gráfico simples**.|
|*Protótipo de gráfico*|Selecione um protótipo de gráfico para exibir gráficos descobertos pelo protótipo de gráfico.<br>Este parâmetro está disponível se *Origem* estiver definido como "Protótipo de gráfico".|
|*Protótipo de item*|Selecione um protótipo de item para exibir gráficos simples para itens descobertos pelo protótipo de item.<br>Este parâmetro está disponível se *Origem* estiver definido como "Protótipo de gráfico simples".|
|*Período de tempo*|Defina um período de tempo para exibir dados nos gráficos. Selecione a [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para o período de tempo:<br>**Dashboard** - define o seletor *Período de tempo* como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Mostrar legenda*|Desmarque esta caixa para ocultar a legenda nos gráficos (marcada por padrão).|
|*Substituir host*|Selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Colunas*|Digite o número de colunas de gráficos a serem exibidas em um widget de protótipo de gráfico.|
|*Linhas*|Digite o número de linhas de gráficos a serem exibidas em um widget de protótipo de gráfico.|

A legenda do gráfico consiste em três seções:

-   Itens e seus valores agregados
-   Percentis (se configurados)
-   Triggers (se houver algum associado aos itens exibidos)

Se a altura do gráfico dentro do widget for insuficiente, a legenda pode não ser exibida ou pode ser exibida apenas parcialmente.
Triggers e percentis são ocultados primeiro, seguidos pela legenda do item.
Para exibir a legenda completa, aumente o tamanho vertical do widget.

::: noteclassic
Não é possível exibir mais de 3 linhas de trigger.
Se houver mais triggers, as triggers com menor severidade terão prioridade para exibição.
:::

Embora os parâmetros *Colunas* e *Linhas* permitam ajustar mais de um gráfico no widget, ainda pode haver mais gráficos descobertos do que colunas/linhas no widget.
Neste caso, a paginação fica disponível no widget, e um cabeçalho deslizante permite alternar entre as páginas usando as setas esquerda e direita:

![](../../../../../../assets/en/manual/config/visualization/host_dashboards_discovered.png)

[comment]: # ({/ca542e79-59ea4161})
