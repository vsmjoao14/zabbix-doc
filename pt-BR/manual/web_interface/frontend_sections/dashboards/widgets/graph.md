[comment]: # ({e3decbd5-167707a1})
# 9 Gráfico

[comment]: # ({/e3decbd5-167707a1})

[comment]: # ({bd8ad980-21bacb3e})
#### Visão geral

O widget de gráfico fornece uma maneira moderna e versátil de visualizar dados
coletados pelo Zabbix usando uma técnica de desenho de imagem vetorial. Este widget de
gráfico é suportado desde o Zabbix 4.0. Observe que o widget de gráfico
suportado antes do Zabbix 4.0 ainda pode ser usado como [Gráfico
(clássico)](/manual/web_interface/frontend_sections/dashboards/widgets/graph_classic).
Veja também a seção [*Adicionando widgets*](/manual/web_interface/frontend_sections/dashboards#adding-widgets)
na página *Dashboards* para mais detalhes.

[comment]: # ({/bd8ad980-21bacb3e})

[comment]: # ({01e38353-b1257d27})
#### Configuração

Para configurar, selecione *Gráfico* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_dataset.png){width="600"}

[comment]: # ({/01e38353-b1257d27})

[comment]: # ({bf7ba632-d1f705fb})
#### Conjunto de dados

A aba **Conjunto de dados** permite selecionar dados para o gráfico adicionando conjuntos de dados.
Dois tipos de conjuntos de dados podem ser adicionados:

-   *Padrões de item* - os dados dos itens correspondentes são exibidos. O gráfico é desenhado usando diferentes tons de uma única cor para cada item.
-   *Lista de itens* - os dados dos itens selecionados são exibidos. O gráfico é desenhado usando cores diferentes para cada item.

Por padrão, um conjunto de dados de *Padrões de item* é adicionado.

|   |   |   |
|-|----------|----------------------------------------|
|*Conjunto de dados*|<|Para o conjunto de dados de **Padrões de item**:<br>Selecione ou insira padrões de host e item; os dados dos itens que corresponderem a esses padrões serão exibidos no gráfico; até 50 itens podem ser exibidos.<br>Padrões curinga podem ser usados para a seleção (por exemplo, `*` retornará resultados que correspondam a zero ou mais caracteres).<br>Para especificar um padrão curinga, insira a string manualmente e pressione *Enter*.<br>O símbolo curinga é sempre interpretado, portanto não é possível adicionar, por exemplo, um item chamado *item\** individualmente se houver outros itens correspondentes (por exemplo, *item2*, *item3*).<br>Especificar padrões de host e item é obrigatório para conjuntos de dados de "Padrões de item".<br>Veja também: [Detalhes da configuração do conjunto de dados](#data-set-configuration-details).<br><br>Para o conjunto de dados de **Lista de itens**:<br>Selecione itens para o gráfico clicando no botão *Adicionar item*.<br>Desde o Zabbix 7.0.1, você também pode selecionar widgets compatíveis como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para itens clicando no botão *Adicionar widget*.<br>Especificar itens ou widgets é obrigatório para conjuntos de dados de "Lista de itens".<br>Veja também: [Detalhes da configuração do conjunto de dados](#data-set-configuration-details).<br><br>Observe que somente tipos de item numéricos são permitidos.<br><br>Ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards), o parâmetro para especificar padrões de host não está disponível, e o parâmetro para especificar uma lista de itens permite selecionar apenas os [itens configurados no template](/manual/config/templates/template#adding-items-triggers-graphs).|
| |*Desenho*|Escolha o tipo de desenho da métrica.<br>Tipos de desenho possíveis: *Linha* (definido por padrão), *Pontos*, *Escada* e *Barra*.<br>Observe que, se houver apenas um ponto de dados no gráfico de linha/escada, ele será desenhado como um ponto independentemente do tipo de desenho. O tamanho do ponto é calculado a partir da largura da linha, mas não pode ser menor que 3 pixels, mesmo que a largura da linha seja menor.|
|^|*Empilhado*|Marque a caixa de seleção para exibir os dados de forma empilhada (áreas preenchidas exibidas).<br>Esta opção é desabilitada quando o tipo de desenho *Pontos* está selecionado.|
|^|*Largura*|Defina a largura da linha.<br>Esta opção está disponível quando o tipo de desenho *Linha* ou *Escada* está selecionado.|
|^|*Tamanho do ponto*|Defina o tamanho do ponto.<br>Esta opção está disponível quando o tipo de desenho *Pontos* está selecionado.|
|^|*Transparência*|Defina o nível de transparência.|
|^|*Preenchimento*|Defina o nível de preenchimento.<br>Esta opção está disponível quando o tipo de desenho *Linha* ou *Escada* está selecionado.|
|^|*Dados ausentes*|Selecione a opção para exibir dados ausentes:<br>**Nenhum** - a lacuna é deixada vazia;<br>**Conectado** - dois valores de borda são conectados;<br>**Tratar como 0** - os dados ausentes são exibidos como valores 0;<br>**Último conhecido** - os dados ausentes são exibidos com o mesmo valor do último valor conhecido; não se aplica ao tipo de desenho *Pontos* e *Barra*.|
|^|*Eixo Y*|Selecione o lado do gráfico em que o eixo Y será exibido.|
|^|*Deslocamento de tempo*|Especifique o deslocamento de tempo, se necessário.<br>Você pode usar [sufixos de tempo](/manual/appendix/suffixes#time_suffixes) neste campo. Valores negativos são permitidos.|
|^|*Função de agregação*|Especifique qual função de agregação usar para cada item no conjunto de dados dentro do [*Período*](#time-period) selecionado:<br>**min** - exibir o menor valor;<br>**max** - exibir o maior valor;<br>**avg** - exibir o valor médio;<br>**sum** - exibir a soma dos valores;<br>**count** - exibir a contagem de valores;<br>**first** - exibir o primeiro valor;<br>**last** - exibir o último valor.<br>Se **not used** estiver selecionado, todos os valores serão exibidos (sem agregação).<br><br>A agregação permite exibir um valor agregado para o intervalo escolhido (5 minutos, uma hora, um dia), em vez de todos os valores.<br>Somente dados numéricos podem ser exibidos para *min*, *max*, *avg* e *sum*. Para *count*, dados não numéricos serão convertidos em numéricos.<br>Veja também: [Agregação em gráficos](/manual/config/visualization/graphs/aggregate).|
|^|*Intervalo de agregação*|Especifique o intervalo para agregar valores.<br>Você pode usar [sufixos de tempo](/manual/appendix/suffixes#time_suffixes) neste campo. Um valor numérico sem sufixo será considerado em segundos.<br><br>Observe que, se o widget estiver configurado para exibir dados históricos com base em [trends](/manual/config/items/history_and_trends#keeping-trends) (*Seleção de dados históricos* estiver definida como *Trends* ou *Auto*), recomenda-se usar um intervalo de agregação que seja múltiplo de 1 hora (por exemplo, 3600, 60m, 1h, 3h etc.). Trends armazenam valores agregados por hora, portanto usar um intervalo de agregação que não seja múltiplo de 1 hora (por exemplo, 100s, 7min, 15min, 90min etc.) pode levar a resultados difíceis de interpretar.|
|^|*Agregar*|Especifique se deve agregar:<br>**Cada item** - cada item no conjunto de dados será agregado e exibido separadamente;<br>**Conjunto de dados** - todos os itens do conjunto de dados serão agregados e exibidos como um único valor.|
|^|*Aproximação*|Especifique qual valor exibir quando existir mais de um valor por pixel vertical do gráfico:<br>**all** - exibir os menores, os maiores e os valores médios;<br>**min** - exibir o menor valor;<br>**max** - exibir o maior valor;<br>**avg** - exibir o valor médio.<br><br>Esta configuração é útil ao exibir um gráfico para um grande período de tempo com intervalo de atualização frequente (como um ano de valores coletados a cada 10 minutos).|
|^|*Rótulo do conjunto de dados*|Especifique o rótulo do conjunto de dados exibido na configuração de *Conjunto de dados* do gráfico e na *Legenda* do gráfico (para conjuntos de dados agregados).<br>Todos os conjuntos de dados são numerados, incluindo aqueles com um *Rótulo do conjunto de dados* especificado. Se nenhum rótulo for especificado, o conjunto de dados será rotulado automaticamente de acordo com seu número (por exemplo, "Conjunto de dados #2", "Conjunto de dados #3" etc.). A numeração dos conjuntos de dados é recalculada após reordenar/arrastar conjuntos de dados.<br>Rótulos de conjunto de dados muito longos serão encurtados para caber onde forem exibidos (por exemplo, "Número de proc...").|

[comment]: # ({/bf7ba632-d1f705fb})

[comment]: # ({d1ccde1d-63c8cd81})
##### Detalhes da configuração do conjunto de dados

Os conjuntos de dados existentes são exibidos em uma lista. Você pode:

-   Clicar no ícone ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/move_icon.png) de mover e arrastar um conjunto de dados para um novo local na lista.
-   Clicar no ícone ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/expand_icon.png) de expandir para expandir os detalhes do conjunto de dados. Quando expandido, este ícone se transforma em um ícone ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/collapse_icon.png) de recolher.
-   Clicar no ícone ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/color_icon.png) de cor para alterar a cor, seja pelo seletor de cores ou manualmente. Para o conjunto de dados *Padrões de item*, a cor é usada para calcular diferentes tons de cor para cada item. Para o conjunto de dados *Lista de itens*, a cor é usada para o item especificado.
-   Clicar no botão *Adicionar novo conjunto de dados* para adicionar um conjunto de dados vazio, permitindo selecionar padrões de host e item.
    Se você clicar no ícone apontando para baixo ao lado do botão *Adicionar novo conjunto de dados*, um menu suspenso aparecerá, permitindo adicionar um novo conjunto de dados *Padrões de item* ou *Lista de itens* ou permitindo *Clonar* o conjunto de dados atualmente aberto. Se todos os conjuntos de dados estiverem recolhidos, a opção *Clonar* não estará disponível.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/graph_dataset_add.png)

[comment]: # ({/d1ccde1d-63c8cd81})

[comment]: # ({253be0c6-4bf7d5e9})
O conjunto de dados **Padrões de item** contém os campos *Padrões de host* e *Padrões de item*, que reconhecem nomes completos ou padrões contendo um caractere curinga (\*).
Esta funcionalidade permite selecionar todos os nomes de host e nomes de item que contenham o padrão selecionado.
Ao digitar o nome do item ou padrão de item no campo *Padrões de item*, apenas os itens pertencentes ao(s) nome(s) de host selecionado(s) são exibidos na lista suspensa.

Por exemplo, ao digitar o padrão **z\*** no campo *Padrões de host*, a lista suspensa exibe todos os nomes de host que contêm esse padrão: **z\*, Zabbix server, Zabbix proxy**.
Após pressionar *Enter*, esse padrão é aceito e exibido como **z\***.
Da mesma forma, ao digitar o padrão **a\*** no campo *Padrões de item*, a lista suspensa exibe todos os nomes de item que contêm esse padrão: **a\*, Available memory, Available memory in %**.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/graph_widget_it_host_pattern_1.png){width="600"}

Após pressionar *Enter*, o padrão é aceito e exibido como **a\***. O gráfico então exibe todos os itens pertencentes ao(s) nome(s) de host selecionado(s).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/graph_widget_it_host_pattern_2.png){width="600"}

[comment]: # ({/253be0c6-4bf7d5e9})

[comment]: # ({259b6979-e1c76a52})
O conjunto de dados **Lista de items** contém o botão *Adicionar item* que permite adicionar items para serem exibidos no gráfico.
Desde o Zabbix 7.0.1, você também pode adicionar widgets compatíveis como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para items clicando no botão *Adicionar widget*.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/graph_widget_it_item_list_1.png){width="600"}

Por exemplo, clicar no botão *Adicionar item* abre uma janela pop-up contendo um parâmetro *Host*.
Após selecionar um host, todos os seus items disponíveis para seleção são exibidos em uma lista.
Após selecionar um ou mais items, eles serão exibidos na lista de items do conjunto de dados e no gráfico.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/graph_widget_it_item_list_2.png){width="600"}

[comment]: # ({/259b6979-e1c76a52})

[comment]: # ({4491b386-efef79c8})
#### Opções de exibição

A aba **Opções de exibição** permite definir a seleção de dados do histórico:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_displaying_options.png)

|   |   |
|--|--------|
|*Seleção de dados do histórico*|Defina a fonte dos dados do gráfico:<br>**Auto** - os dados são obtidos de acordo com o [algoritmo](/manual/config/visualization/graphs/simple#generating_from_historytrends) de gráfico clássico (padrão);<br>**Histórico** - dados do histórico;<br>**Tendências** - dados das tendências.|
|*Triggers simples*|Marque a caixa para mostrar os limiares de trigger para triggers simples. Os limiares serão desenhados como linhas tracejadas usando a cor de severidade do trigger.<br>Um trigger simples é um trigger com uma função (apenas `last`, `max`, `min`, `avg`) para um item na expressão.<br>No máximo três triggers podem ser desenhados. Observe que o trigger deve estar dentro do intervalo desenhado para ser visível.|
|*Tempo de trabalho*|Marque a caixa para mostrar o tempo de trabalho no gráfico. O tempo de trabalho (dias úteis) é exibido nos gráficos como um fundo branco, enquanto o tempo não útil é exibido em cinza (com o tema padrão *Original blue* do frontend).|
|*Linha de percentil (esquerda)*|Marque a caixa e insira o valor do percentil para mostrar o percentil especificado como uma linha no eixo Y esquerdo do gráfico.<br>Se, por exemplo, um percentil de 95% for definido, então a linha de percentil estará no nível onde 95 por cento dos valores ficam abaixo.|
|*Linha de percentil (direita)*|Marque a caixa e insira o valor do percentil para mostrar o percentil especificado como uma linha no eixo Y direito do gráfico.<br>Se, por exemplo, um percentil de 95% for definido, então a linha de percentil estará no nível onde 95 por cento dos valores ficam abaixo.|

[comment]: # ({/4491b386-efef79c8})

[comment]: # ({2d41b758-a747b952})
#### Período de tempo

A aba **Período de tempo** permite definir um período de tempo para exibir dados no gráfico:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_time_period.png)

|   |   |
|--|--------|
|*Período de tempo*|Selecione a [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para o período de tempo:<br>**Dashboard** - define o seletor *Período de tempo* como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>[Sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|

[comment]: # ({/2d41b758-a747b952})

[comment]: # ({c50c2a8e-ec3778fa})
#### Eixos
A aba **Eixos** permite personalizar como os eixos são exibidos:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_axes.png)

|   |   |
|--|--------|
|*Y à esquerda*|Marque esta caixa de seleção para tornar o eixo Y à esquerda visível.<br>A caixa de seleção pode estar desabilitada se não estiver selecionada na aba *Conjunto de dados* ou em *Substituições*.|
|*Y à direita*|Marque esta caixa de seleção para tornar o eixo Y à direita visível.<br>A caixa de seleção pode estar desabilitada se não estiver selecionada na aba *Conjunto de dados* ou em *Substituições*.|
|*Eixo X*|Desmarque esta caixa de seleção para ocultar o eixo X (marcada por padrão).|
|*Mín*|Defina o valor mínimo do eixo correspondente.<br>O valor mínimo do intervalo visível do eixo Y é especificado.|
|*Máx*|Defina o valor máximo do eixo correspondente.<br>O valor máximo do intervalo visível do eixo Y é especificado.|
|*Unidades*|Escolha a unidade para os valores do eixo do gráfico no menu suspenso.<br>Se a opção *Auto* for escolhida, os valores do eixo serão exibidos usando as unidades do primeiro item do eixo correspondente.<br>A opção *Estático* permite atribuir um nome personalizado ao eixo correspondente. Se a opção *Estático* for escolhida e o campo de entrada *valor* for deixado em branco, o nome do eixo correspondente consistirá apenas em um valor numérico.|

[comment]: # ({/c50c2a8e-ec3778fa})

[comment]: # ({ed8b5c97-b12a63bc})
#### Legenda

A aba **Legenda** permite personalizar a legenda do gráfico:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_legend.png){width="600"}

|   |   |
|--|--------|
|*Exibir legenda*|Desmarque esta caixa para ocultar a legenda no gráfico (marcada por padrão).|
|*Exibir min/méd/máx*|Marque esta caixa para exibir os valores mínimo, médio e máximo do item na legenda.|
|*Exibir função de agregação*|Marque esta caixa para exibir a função de agregação na legenda.|
|*Linhas*|Selecione o modo de exibição das linhas da legenda:<br>**Fixo** - o número de linhas exibidas é determinado pelo valor do parâmetro *Número de linhas*;<br>**Variável** - o número de linhas exibidas é determinado pela quantidade de items configurados, sem exceder o valor do parâmetro *Número máximo de linhas*.|
|*Número de linhas/*<br>*Número máximo de linhas*|Se *Linhas* estiver definido como "Fixo", defina o número de linhas da legenda a serem exibidas (1-10).<br>Se *Linhas* estiver definido como "Variável", defina o número máximo de linhas da legenda a serem exibidas (1-10).|
|*Número de colunas*|Defina o número de colunas da legenda a serem exibidas (1-4).<br>Este parâmetro está disponível se *Exibir min/méd/máx* estiver desmarcado.|

[comment]: # ({/ed8b5c97-b12a63bc})

[comment]: # ({e0d21e71-07ed8642})
#### Problemas

A aba **Problemas** permite personalizar a exibição de problemas:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_problems.png){width="600"}

|   |   |
|--|--------|
|*Exibir problemas*|Marque esta caixa de seleção para habilitar a exibição de problemas no gráfico (desmarcada, ou seja, desabilitada por padrão).|
|*Apenas itens selecionados*|Marque esta caixa de seleção para incluir apenas problemas dos itens selecionados a serem exibidos no gráfico.|
|*Hosts de problema*|Selecione os hosts de problema a serem exibidos no gráfico.<br><br>Padrões curinga podem ser usados (por exemplo, `*` retornará resultados que correspondam a zero ou mais caracteres).<br>Para especificar um padrão curinga, basta digitar a string manualmente e pressionar *Enter*.<br>Enquanto você digita, observe como todos os hosts correspondentes são exibidos no menu suspenso.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Gravidade*|Marque as gravidades dos problemas para filtrar os problemas a serem exibidos no gráfico.<br>Se nenhuma gravidade for marcada, todos os problemas serão exibidos.|
|*Problema*|Especifique o nome do problema a ser exibido no gráfico.|
|*Tags de problema*|Especifique tags de problema para limitar o número de problemas exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|

[comment]: # ({/e0d21e71-07ed8642})

[comment]: # ({b8d2e4c7-bb195e90})
#### Substituições

A aba **Substituições** permite adicionar substituições personalizadas para conjuntos de dados:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/graph_overrides.png){width="600"}

As substituições são úteis quando vários items são selecionados para um conjunto de dados usando o caractere curinga `*` e você deseja alterar como os items são exibidos por padrão (por exemplo, cor base padrão ou qualquer outra propriedade).

As substituições existentes (se houver) são exibidas em uma lista. Para adicionar uma nova substituição:

-   Clique no botão
    ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/add_override.png)
-   Selecione hosts e items para a substituição. Alternativamente, você pode inserir padrões de host e item. Padrões com caracteres curinga podem ser usados (por exemplo, `*` retornará resultados que correspondam a zero ou mais caracteres). Para especificar um padrão com curinga, basta inserir a string manualmente e pressionar *Enter*. Enquanto você digita, observe como todos os hosts correspondentes são exibidos no menu suspenso. O símbolo curinga é sempre interpretado, portanto, não é possível adicionar, por exemplo, um item chamado "item\*" individualmente se houver outros items correspondentes (por exemplo, item2, item3). Os parâmetros de padrão de host e padrão de item são obrigatórios.
    O parâmetro para especificar padrões de host não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).
    O parâmetro para especificar uma lista de items permite selecionar apenas [items configurados no template](/manual/config/templates/template#adding-items-triggers-graphs) ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).
-   Clique em
    ![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/add_override2.png),
    para selecionar os parâmetros de substituição. Pelo menos um parâmetro de substituição deve ser selecionado. Para descrições dos parâmetros, consulte a aba *Conjunto de dados* acima.

As informações exibidas pelo widget de gráfico podem ser baixadas como uma imagem .png usando o [menu do widget](/manual/web_interface/frontend_sections/dashboards#widget_menu):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/graph_widget_as_png.png)

Uma captura de tela do widget será salva na pasta Downloads.

[comment]: # ({/b8d2e4c7-bb195e90})
