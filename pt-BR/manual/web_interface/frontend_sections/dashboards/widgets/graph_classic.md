[comment]: # ({e66cbe53-84b81c15})
# 10 Gráfico (clássico)

[comment]: # ({/e66cbe53-84b81c15})

[comment]: # ({57f0025a-57f0025a})
#### Visão geral

No widget de gráfico clássico, você pode exibir um único gráfico personalizado ou gráfico simples.

[comment]: # ({/57f0025a-57f0025a})

[comment]: # ({92f0ed97-70ee38b8})
#### Configuração

Para configurar, selecione *Gráfico (clássico)* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/graph_classic.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Fonte*|Selecione o tipo de gráfico:<br>**Gráfico** - [gráfico personalizado](/manual/config/visualization/graphs/custom);<br>**Gráfico simples** - [gráfico simples](/manual/config/visualization/graphs/simple).|
|*Gráfico*|Selecione o gráfico personalizado a ser exibido.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para gráficos.<br>Este parâmetro está disponível se *Fonte* estiver definido como "Gráfico".|
|*Item*|Selecione o item a ser exibido em um gráfico simples.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para itens.<br>Este parâmetro está disponível se *Fonte* estiver definido como "Gráfico simples".|
|*Período de tempo*|Defina um período de tempo para exibir os dados no gráfico. Selecione a [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para o período de tempo:<br>**Dashboard** - define o seletor *Período de tempo* como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Mostrar legenda*|Desmarque esta caixa para ocultar a legenda no gráfico (marcada por padrão).|
|*Substituir host*|Selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

A legenda do gráfico consiste em três seções:

-   Itens e seus valores agregados
-   Percentis (se configurados)
-   Triggers (se houver algum associado aos itens exibidos)

Se a altura do gráfico dentro do widget for insuficiente, a legenda pode não ser exibida ou pode ser exibida apenas parcialmente. 
Triggers e percentis são ocultados primeiro, seguidos pela legenda do item.
Para exibir a legenda completa, aumente o tamanho vertical do widget.

::: noteclassic
Não mais que 3 linhas de trigger podem ser exibidas. 
Se houver mais triggers, as triggers com menor severidade terão prioridade para
exibição.
:::

As informações exibidas pelo widget de gráfico clássico podem ser baixadas como imagem *.png* usando o [menu do widget](/manual/web_interface/frontend_sections/dashboards#widget_menu):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/graph_download.png)

Uma captura de tela do widget será salva na pasta *Downloads*.

[comment]: # ({/92f0ed97-70ee38b8})
