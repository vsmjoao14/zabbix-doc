[comment]: # ({0a5b80a4-04251815})
# 1 Dashboard widgets

[comment]: # ({/0a5b80a4-04251815})

[comment]: # ({5d4749bc-6b9b82d5})
#### Visão geral

Esta seção fornece detalhes dos parâmetros que são comuns para widgets de [dashboard](/manual/web_interface/frontend_sections/dashboards).

#### Parâmetros comuns

Os seguintes parâmetros são comuns para todos os widgets:

|   |   |
|--|--------|
|*Nome*|Digite um nome para o widget.|
|*Intervalo de atualização*|Configure o intervalo de atualização padrão.<br><br>Os intervalos de atualização padrão para widgets variam de *Sem atualização* a *15 minutos*, dependendo do tipo de widget. Por exemplo:<br>- *Sem atualização* para o widget *URL*;<br>- *1 minuto* para o widget *Log de ações*;<br>- *15 minutos* para o widget *Relógio*.<br><br>Os intervalos de atualização podem ser definidos para um valor padrão para todos os usuários. Altere o dashboard para o [modo de edição](/manual/web_interface/frontend_sections/dashboards#viewing-a-dashboard), clique no botão para [editar um widget](/manual/web_interface/frontend_sections/dashboards#editing-widgets) e selecione o intervalo de atualização desejado na lista suspensa.<br><br>Cada usuário também pode definir seu próprio intervalo de atualização do widget. No [modo de visualização](/manual/web_interface/frontend_sections/dashboards#viewing-a-dashboard) do dashboard, clique nos três pontos ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/edit_button_widget_view.png) em um widget e selecione o intervalo de atualização desejado na lista suspensa. Observe que o intervalo de atualização exclusivo do usuário tem prioridade sobre a configuração do widget e é preservado mesmo quando a configuração do widget é modificada.|
|*Mostrar cabeçalho*|Marque a caixa de seleção para exibir permanentemente o cabeçalho do widget.<br>Quando desmarcado, o cabeçalho é ocultado para economizar espaço e torna-se visível apenas ao passar o mouse sobre o widget (tanto nos modos de visualização quanto de edição). O cabeçalho também fica semi-visível ao arrastar um widget para um novo local.|

#### Parâmetros específicos

Para ver os parâmetros específicos de cada widget, acesse as páginas individuais dos widgets:

-   [Log de ações](/manual/web_interface/frontend_sections/dashboards/widgets/action_log)
-   [Relógio](/manual/web_interface/frontend_sections/dashboards/widgets/clock)
-   [Visão geral dos dados](/manual/web_interface/frontend_sections/dashboards/widgets/data_overview) (obsoleto; será removido na próxima versão principal)
-   [Status de descoberta](/manual/web_interface/frontend_sections/dashboards/widgets/discovery_status)
-   [Gráficos favoritos](/manual/web_interface/frontend_sections/dashboards/widgets/favorite_graphs)
-   [Mapas favoritos](/manual/web_interface/frontend_sections/dashboards/widgets/favorite_maps)
-   [Medidor](/manual/web_interface/frontend_sections/dashboards/widgets/gauge)
-   [Geomapa](/manual/web_interface/frontend_sections/dashboards/widgets/geomap)
-   [Gráfico](/manual/web_interface/frontend_sections/dashboards/widgets/graph)
-   [Gráfico (clássico)](/manual/web_interface/frontend_sections/dashboards/widgets/graph_classic)
-   [Protótipo de gráfico](/manual/web_interface/frontend_sections/dashboards/widgets/graph_prototype)
-   [Favo de mel](/manual/web_interface/frontend_sections/dashboards/widgets/honeycomb)
-   [Disponibilidade do host](/manual/web_interface/frontend_sections/dashboards/widgets/host_availability)
-   [Navegador de host](/manual/web_interface/frontend_sections/dashboards/widgets/host_navigator)
-   [Histórico do item](/manual/web_interface/frontend_sections/dashboards/widgets/item_history)
-   [Navegador de item](/manual/web_interface/frontend_sections/dashboards/widgets/item_navigator)
-   [Valor do item](/manual/web_interface/frontend_sections/dashboards/widgets/item_value)
-   [Mapa](/manual/web_interface/frontend_sections/dashboards/widgets/map)
-   [Árvore de navegação do mapa](/manual/web_interface/frontend_sections/dashboards/widgets/map_tree)
-   [Gráfico de pizza](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart)
-   [Hosts com problemas](/manual/web_interface/frontend_sections/dashboards/widgets/problem_hosts)
-   [Problemas](/manual/web_interface/frontend_sections/dashboards/widgets/problems)
-   [Problemas por severidade](/manual/web_interface/frontend_sections/dashboards/widgets/problems_severity)
-   [Relatório de SLA](/manual/web_interface/frontend_sections/dashboards/widgets/sla_report)
-   [Informações do sistema](/manual/web_interface/frontend_sections/dashboards/widgets/system)
-   [Principais hosts](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts)
-   [Principais triggers](/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers)
-   [Visão geral das triggers](/manual/web_interface/frontend_sections/dashboards/widgets/trigger_overview)
-   [URL](/manual/web_interface/frontend_sections/dashboards/widgets/url)
-   [Monitoramento web](/manual/web_interface/frontend_sections/dashboards/widgets/web_monitoring)

[comment]: # ({/5d4749bc-6b9b82d5})

[comment]: # ({94fea10c-73464aae})
#### Parâmetros dinâmicos

Vários widgets possuem parâmetros que permitem compartilhar dados de configuração entre outros widgets ou o dashboard.

[comment]: # ({/94fea10c-73464aae})

[comment]: # ({97b3a773-f5a45091})
##### Grupos de hosts, Hosts, Item, Lista de items

Os parâmetros *Grupos de hosts*, *Hosts*, *Item* e *Lista de items* (desde o Zabbix 7.0.1) permitem selecionar as respectivas entidades ou uma fonte de dados contendo grupos de hosts, hosts ou items para os quais o widget pode exibir dados.

Para os parâmetros *Grupos de hosts*, *Item* e *Lista de items*, a fonte de dados pode ser um widget compatível do mesmo dashboard.

Para o parâmetro *Hosts*, a fonte de dados pode ser um widget compatível do mesmo dashboard ou o próprio dashboard.

::: noteclassic
O widget *Mapa* também pode transmitir dados de grupo de hosts e host para widgets compatíveis.
Para mais informações, consulte [Comportamento do widget](#widget-behavior).
:::

[comment]: # ({/97b3a773-f5a45091})

[comment]: # ({29f4f0bb-321a9686})
##### Substituir host

O parâmetro *Substituir host* permite selecionar uma fonte de dados contendo um host para o qual o widget pode exibir dados.
A fonte de dados pode ser um widget compatível do mesmo dashboard ou o próprio dashboard.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/override_host.png){width="600"}

-   Para especificar um [widget compatível](#widget-compatibility), digite seu nome e selecione-o.
    Como alternativa, clique no botão *Selecionar* (ou no botão suspenso e, em seguida, em "Widget") para abrir um pop-up com os widgets disponíveis.

-   Para especificar um dashboard, clique no botão suspenso e, em seguida, em "Dashboard".
    Após [salvar](/manual/web_interface/frontend_sections/dashboards#editing-a-dashboard) o dashboard, o seletor *Host* aparecerá na parte superior do dashboard.

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/dynamic_selection.png){width="600"}

[comment]: # ({/29f4f0bb-321a9686})

[comment]: # ({76893c3d-e27baf62})
##### Período de tempo

O parâmetro *Período de tempo* permite selecionar uma fonte de dados contendo um período de tempo para o qual o widget pode exibir dados.
A fonte de dados pode ser um widget compatível do mesmo dashboard, o próprio dashboard ou o período de tempo configurado no próprio widget.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/time_period.png)

-   Para especificar um [widget compatível](#widget-compatibility), defina *Período de tempo* como "Widget", insira seu nome e selecione-o.
    Alternativamente, clique no botão *Selecionar* para abrir um pop-up com os widgets disponíveis.

-   Para especificar um dashboard, defina *Período de tempo* como "Dashboard".
    Após [salvar](/manual/web_interface/frontend_sections/dashboards#editing-a-dashboard) o dashboard, o [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) aparecerá no topo do dashboard.

-   Para configurar o período de tempo no próprio widget, defina *Período de tempo* como "Personalizado" e insira ou selecione o início e o fim do período de tempo.

::: noteclassic
Independentemente da configuração de *Período de tempo* do widget, widgets compatíveis podem usá-lo como fonte de dados para o período de tempo.
:::

[comment]: # ({/76893c3d-e27baf62})

[comment]: # ({caa09336-3ecd53f4})
##### Comportamento do widget

Os widgets diferem em como **transmitem** dados para outros widgets.

Todos os widgets capazes de transmitir dados começam a fazê-lo automaticamente após a criação.
Por exemplo, o widget *Gráfico* transmite imediatamente os dados do período de tempo para os widgets ouvintes.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_constant.png){width="600"}

Widgets que suportam a seleção de entidades (por exemplo, *Navegador de item*) transmitem automaticamente os dados para a primeira entidade disponível.
Por exemplo, o widget *Navegador de item* transmite dados para o primeiro item em sua lista de itens.
Quando um item diferente é selecionado, ele transmite dados para esse item.
Ao passar o mouse, o item é destacado em azul claro; ao selecionar, é destacado em amarelo.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_selected_item.png){width="600"}

O widget *Mapa* também transmite automaticamente os dados para o primeiro elemento disponível (por exemplo, host), que está mais próximo do canto superior esquerdo da área de visualização do widget (para o widget *Geomapa*, o mais próximo do centro da área de visualização do widget).
Quando um elemento diferente é selecionado, ele transmite dados para esse elemento.
Ao passar o mouse, o elemento é destacado em azul claro; ao selecionar, é destacado em azul escuro.

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_selected_map.png){width="600"}

::: noteclassic
Antes do Zabbix 7.0.7, alguns widgets transmitem dados automaticamente, enquanto outros exigem que uma entidade seja selecionada primeiro.
Por exemplo, o widget *Navegador de item* transmite dados do item apenas quando um item específico é selecionado.
:::

Os widgets também têm comportamentos específicos ao **ouvir** dados de outros widgets:

-   Se o widget fonte de dados não estiver transmitindo dados, o widget ouvinte entra no estado *Aguardando dados*.
-   Se o widget fonte de dados foi excluído, substituído por um widget incompatível ou movido para outra página do dashboard, o widget ouvinte entra no estado *Widget referenciado indisponível*.
-   Se o host especificado na fonte de dados (widget ou dashboard) não possui a entidade configurada no widget ouvinte (item, gráfico, mapa, etc.) ou se o usuário não tem permissões para acessar o host, o widget ouvinte exibe a seguinte mensagem: *"Sem permissões para o objeto referenciado ou ele não existe!"*

![](../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widget_behavior_nodata.png)

Para as capacidades de transmissão e escuta de cada widget, consulte [Compatibilidade de widgets](#widget-compatibility).

[comment]: # ({/caa09336-3ecd53f4})

[comment]: # ({115e1098-6c9c6f9e})
##### Compatibilidade dos widgets

Alguns widgets podem transmitir dados de configuração para outros widgets, alguns podem escutar dados e alguns podem fazer ambos. Por exemplo:

-   O widget *Action log* só pode recuperar dados de período de tempo dos widgets *Graph*, *Graph (classic)* e *Graph prototype*.
-   O widget *Geomap* pode transmitir dados de host para widgets que os escutam (*Data overview*, *Honeycomb*, etc.) e também pode escutar dados de grupo de hosts e de host de widgets que os transmitem (*Honeycomb*, *Problem hosts*, etc.).
-   O widget *Clock* não pode transmitir nem escutar nenhum dado.

A tabela a seguir descreve as capacidades de transmissão e escuta de cada widget.

|Widget|Transmite|Escuta|
|--|----|----|
|*Action log*|-|Período de tempo|
|*Clock*|-|-|
|*Data overview*|-|Grupos de hosts, Hosts|
|*Discovery status*|-|-|
|*Favorite graphs*|-|-|
|*Favorite maps*|-|-|
|*Gauge*|-|Hosts, Items|
|*Geomap*|Hosts|Grupos de hosts, Hosts|
|*Graph*|Período de tempo|Items, Período de tempo|
|*Graph (classic)*|Período de tempo|Hosts, Items, Graphs, Período de tempo|
|*Graph prototype*|Período de tempo|Hosts, Período de tempo|
|*Honeycomb*|Hosts, Items|Grupos de hosts, Hosts|
|*Host availability*|-|Grupos de hosts|
|*Host navigator*|Hosts|Grupos de hosts|
|*Item history*|Items|Hosts, Período de tempo|
|*Item navigator*|Items|Grupos de hosts, Hosts|
|*Item value*|-|Hosts, Items, Período de tempo|
|*Map*|Grupos de hosts, Hosts|Maps|
|*Map navigation tree*|Maps|-|
|*Pie chart*|-|Items, Período de tempo|
|*Problem hosts*|Grupos de hosts|Grupos de hosts, Hosts|
|*Problems*|Events|Grupos de hosts, Hosts|
|*Problems by severity*|Grupos de hosts|Grupos de hosts, Hosts|
|*SLA report*|-|-|
|*System information*|-|-|
|*Top hosts*|Hosts|Grupos de hosts, Hosts|
|*Top triggers*|-|Período de tempo|
|*Trigger overview*|-|Grupos de hosts, Hosts|
|*URL*|-|Hosts|
|*Web monitoring*|Grupos de hosts|Grupos de hosts, Hosts|

[comment]: # ({/115e1098-6c9c6f9e})
