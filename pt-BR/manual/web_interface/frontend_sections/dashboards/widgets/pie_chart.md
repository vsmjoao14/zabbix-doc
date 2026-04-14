[comment]: # ({174ba750-168e8cde})
# 20 Gráfico de pizza

[comment]: # ({/174ba750-168e8cde})

[comment]: # ({acdada8d-5cc3e4a5})
#### Visão geral

O widget de gráfico de pizza permite exibir valores de itens selecionados como um gráfico de **pizza** ou **rosca**.

|  |
|-|
|![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_chart.png){width="400"}<br>Gráfico de pizza.|
|![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/doughnut_chart.png){width="400"}<br>Gráfico de rosca.|

Ao passar o mouse, o setor em foco se expande para fora e a legenda desse setor é exibida.
Clicar no setor em foco torna o efeito de destaque permanente, até ser fechado com "x".

Os gráficos são desenhados usando uma técnica de desenho de imagem vetorial.

[comment]: # ({/acdada8d-5cc3e4a5})

[comment]: # ({eff3502a-93b70ac4})
#### Configuração

Para configurar, selecione *Gráfico de pizza* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_dataset.png){width="600"}

[comment]: # ({/eff3502a-93b70ac4})

[comment]: # ({7942e4f5-013fdb30})
#### Conjunto de dados

A aba **Conjunto de dados** permite selecionar dados para o gráfico de pizza adicionando conjuntos de dados.
Dois tipos de conjuntos de dados podem ser adicionados:

-   *Padrões de item* - os dados dos itens correspondentes são exibidos. O gráfico é desenhado usando diferentes tons de uma única cor para cada item.
-   *Lista de itens* - os dados dos itens selecionados são exibidos. O gráfico é desenhado usando cores diferentes para cada item.

Por padrão, um conjunto de dados do tipo *Padrões de item* é adicionado.

|   |   |   |
|-|----------|----------------------------------------|
|*Conjunto de dados*|<|Para o conjunto de dados **Padrões de item**:<br>Selecione ou insira padrões de host e item; os dados dos itens que corresponderem aos padrões informados serão exibidos no gráfico de pizza; até 50 itens podem ser exibidos.<br>Padrões curinga podem ser usados para seleção (por exemplo, `*` retornará resultados que correspondam a zero ou mais caracteres).<br>Para especificar um padrão curinga, insira a string manualmente e pressione *Enter*.<br>O símbolo curinga é sempre interpretado, portanto não é possível adicionar, por exemplo, um item chamado *item\** individualmente se houver outros itens correspondentes (por exemplo, *item2*, *item3*).<br>É obrigatório especificar padrões de host e item para conjuntos de dados do tipo "Padrões de item".<br>Veja também: [Detalhes da configuração do conjunto de dados](#data-set-configuration-details).<br><br>Para o conjunto de dados **Lista de itens**:<br>Selecione itens para o gráfico de pizza clicando no botão *Adicionar item*.<br>A lista suspensa *Tipo* após o nome do item permite selecionar o tipo de exibição para cada item:<br>**Normal** - o valor do item é representado proporcionalmente no gráfico de pizza (padrão);<br>**Total** - o valor do item ocupa todo o gráfico de pizza. Observe que apenas um item "Total" pode existir por gráfico de pizza, e ele será colocado primeiro na legenda do gráfico de pizza. Se um item for definido como "Total", o parâmetro *Agregação do conjunto de dados* (veja abaixo) será desabilitado e definido como "não usado".<br>Desde o Zabbix 7.0.1, você também pode selecionar widgets compatíveis como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para itens clicando no botão *Adicionar widget*. As mesmas opções se aplicam aos widgets e aos itens individuais.<br>É obrigatório especificar itens ou widgets para conjuntos de dados do tipo "Lista de itens".<br>Veja também: [Detalhes da configuração do conjunto de dados](#data-set-configuration-details).<br><br>Observe que somente tipos de item numéricos são permitidos.<br><br>Ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards), o parâmetro para especificar padrões de host não está disponível, e o parâmetro para especificar uma lista de itens permite selecionar apenas os [itens configurados no template](/manual/config/templates/template#adding-items-triggers-graphs).|
| |*Função de agregação*|Especifique qual função de agregação usar para cada item no conjunto de dados dentro do [*Período*](#time-period) selecionado:<br>**min** - exibir o menor valor;<br>**max** - exibir o maior valor;<br>**avg** - exibir o valor médio;<br>**sum** - exibir a soma dos valores;<br>**count** - exibir a contagem de valores;<br>**first** - exibir o primeiro valor;<br>**last** - exibir o último valor (padrão).<br><br>A agregação permite exibir um valor agregado para o intervalo escolhido (5 minutos, uma hora, um dia).<br>Somente dados numéricos podem ser exibidos para *min*, *max*, *avg* e *sum*. Para *count*, dados não numéricos serão convertidos em numéricos.|
|^|*Agregação do conjunto de dados*|Especifique qual função de agregação usar para todo o conjunto de dados:<br>**not used** - sem agregação, os itens são exibidos separadamente (padrão);<br>**min** - exibir o menor valor;<br>**max** - exibir o maior valor;<br>**avg** - exibir o valor médio;<br>**sum** - exibir a soma dos valores;<br>**count** - exibir a contagem de valores.<br><br>A agregação permite exibir um valor agregado para o intervalo (5 minutos, uma hora, um dia) selecionado na aba *Período* ou usado para todo o dashboard.|
|^|*Rótulo do conjunto de dados*|Especifique um rótulo personalizado para o conjunto de dados.<br>O rótulo é exibido na configuração do conjunto de dados e na legenda do gráfico de pizza (para conjuntos de dados agregados).<br>Todos os conjuntos de dados são numerados, inclusive aqueles com um *Rótulo do conjunto de dados* especificado. Se nenhum rótulo for especificado, o conjunto de dados será rotulado automaticamente de acordo com seu número (por exemplo, "Conjunto de dados #2", "Conjunto de dados #3" etc.). A numeração dos conjuntos de dados é recalculada após reordenar/arrastar os conjuntos de dados.<br>Rótulos de conjunto de dados muito longos serão encurtados para caber onde forem exibidos (por exemplo, "Número de proc...").|

[comment]: # ({/7942e4f5-013fdb30})

[comment]: # ({d474b9fd-b4dbf802})
##### Detalhes da configuração do conjunto de dados

Os conjuntos de dados existentes são exibidos em uma lista. Você pode reorganizar, expandir/recolher, alterar cores e clonar esses conjuntos de dados.

Para mais informações, consulte detalhes da configuração do conjunto de dados no widget [*Gráfico*](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set-configuration-details).
Esses detalhes também se aplicam ao widget *Gráfico de pizza*.

[comment]: # ({/d474b9fd-b4dbf802})

[comment]: # ({63ea7ac0-1febaa4b})
#### Opções de exibição

A aba **Opções de exibição** permite definir as opções de seleção e visualização dos dados históricos para o gráfico de pizza:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_displaying_options.png){width="600"}

|   |   |   |   |
|-|-|----------|----------------------------------------|
|*Seleção de dados históricos*|<|<|Selecione a fonte de dados:<br>**Auto** - os dados são obtidos de acordo com o [algoritmo](/manual/config/visualization/graphs/simple#generating_from_historytrends) clássico (padrão);<br>**Histórico** - dados do histórico;<br>**Tendências** - dados das tendências.|
|*Desenhar*|<|<|Selecione o estilo de visualização do gráfico de pizza:<br>**Pizza** - uma pizza completa (os setores ocupam 100% do raio);<br>**Rosquinha** - uma pizza com círculo vazio no meio (os setores usam até 50% do raio).|
|*Espaço entre setores*|<|<|Selecione o tamanho do espaço (em unidades de 0-10) entre os setores (o padrão é "1").|
|*Mesclar setores menores que N%*|<|<|Marque a caixa de seleção para mesclar setores menores que N%.<br>Se ativado, selecione a cor para os setores mesclados e o limite percentual (N) para mesclar pequenos setores.|
|*Estilo de desenho: **Rosquinha*** |<|<|<|
| |*Largura*|<|Selecione a largura da rosquinha: 20, 30, 40 ou 50% (padrão) do raio.|
|^|*Largura da borda*|<|Selecione a largura da borda do setor da rosquinha (0-10).<br>Suportado desde o Zabbix 7.0.1.|
|^|*Mostrar valor total*|<|Marque a caixa de seleção para mostrar o valor total no meio do gráfico de rosquinha.|
|^| |*Tamanho*|Selecione a opção de tamanho para o valor total:<br>**Auto** - o texto é dimensionado automaticamente para caber no meio da rosquinha de forma legível;<br>**Personalizado** - especifique o tamanho do texto como porcentagem da altura total do widget.|
|^|^|*Casas decimais*|Especifique o número de casas decimais para o valor total (0-6).|
|^|^|*Unidades*|Especifique as unidades para o valor total.|
|^|^|*Negrito*|Marque a caixa de seleção para exibir o valor total em negrito.|
|^|^|*Cor*|Selecione a cor para o valor total.|

[comment]: # ({/63ea7ac0-1febaa4b})

[comment]: # ({852a0887-dbd84beb})
#### Período de tempo

A guia **Período de tempo** permite definir um período de tempo personalizado para as configurações de agregação do gráfico de pizza:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_time_period.png){width="600"}

|   |   |
|--|--------|
|*Período de tempo*|Selecione a [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para o período de tempo:<br>**Dashboard** - define o seletor *Período de tempo* como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível (*Gráfico*, *Gráfico (clássico)*, *Protótipo de gráfico*) como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|

[comment]: # ({/852a0887-dbd84beb})

[comment]: # ({dae145c8-5d3f87b1})
#### Legenda

A aba **Legenda** permite personalizar a legenda do gráfico de pizza:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/pie_legend.png){width="600"}

|   |   |
|--|--------|
|*Mostrar legenda*|Desmarque esta caixa de seleção para ocultar a legenda no gráfico de pizza (marcada por padrão).|
|*Mostrar valor*|Marque esta caixa de seleção para mostrar o valor do item na legenda.|
|*Mostrar função de agregação*|Marque esta caixa de seleção para mostrar a função de agregação na legenda.|
|*Linhas*|Selecione o modo de exibição para as linhas da legenda:<br>**Fixo** - o número de linhas exibidas é determinado pelo valor do parâmetro *Número de linhas*;<br>**Variável** - o número de linhas exibidas é determinado pela quantidade de items configurados, sem exceder o valor do parâmetro *Número máximo de linhas*.|
|*Número de linhas/*<br>*Número máximo de linhas*|Se *Linhas* estiver definido como "Fixo", defina o número de linhas da legenda a serem exibidas (1-10).<br>Se *Linhas* estiver definido como "Variável", defina o número máximo de linhas da legenda a serem exibidas (1-10).|
|*Número de colunas*|Defina o número de colunas da legenda a serem exibidas (1-4).<br>Este parâmetro está disponível se *Mostrar valor* estiver desmarcado.|

[comment]: # ({/dae145c8-5d3f87b1})

[comment]: # ({7e378735-78868e0a})
As informações exibidas pelo widget de gráfico de pizza podem ser baixadas como uma imagem *.png* usando o [menu do widget](/manual/web_interface/frontend_sections/dashboards#widget_menu).

Uma captura de tela do widget será salva na pasta *Downloads*.

[comment]: # ({/7e378735-78868e0a})
