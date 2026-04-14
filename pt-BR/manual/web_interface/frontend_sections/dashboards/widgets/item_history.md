[comment]: # ({4e11e4b7-6d59940f})
# 15 Histórico de item

[comment]: # ({/4e11e4b7-6d59940f})

[comment]: # ({1e1f7a1d-ab829a33})
#### Visão geral

O widget de histórico de item exibe os dados mais recentes para vários tipos de item (numérico, caractere, log, texto e binário) em formato de tabela.
Ele também pode mostrar barras de progresso, imagens para tipos de dados binários (útil para [itens de navegador](/manual/config/items/itemtypes/browser)) e destacar valores (útil para [monitoramento de arquivos de log](/manual/config/items/itemtypes/log_items)).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history.png){width="600"}

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_binary.png){width="600"}

Até 1000 registros podem ser exibidos (100 antes do Zabbix 7.0.6).

[comment]: # ({/1e1f7a1d-ab829a33})

[comment]: # ({c8822124-8de20ecd})
#### Configuração

Para configurar, selecione *Histórico do item* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_configuration.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Layout*|Selecione a opção de layout para as colunas do item:<br>**Horizontal** - os itens serão exibidos horizontalmente, os valores verticalmente;<br>**Vertical** - os itens serão exibidos verticalmente, os valores horizontalmente.|
|*Colunas*|Adicione [colunas](#column-configuration) de dados para exibir.<br>A ordem das colunas determina a ordem de exibição.<br>As colunas podem ser reordenadas arrastando-as para cima ou para baixo pela alça antes do nome da coluna.|
|*Exibir linhas*|Especifique o número de linhas de valores do item a serem exibidas.|
|*Substituir host*|Selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Configuração avançada*|Clique no rótulo *Configuração avançada* para exibir as opções de [configuração avançada](#advanced-configuration).|

[comment]: # ({/c8822124-8de20ecd})

[comment]: # ({51b3d0c0-8a3203dd})
#### Configuração de colunas

Para configurar as colunas, clique em *Adicionar* no parâmetro *Colunas*:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_column_configuration.png){width="600"}

[comment]: # ({/51b3d0c0-8a3203dd})

[comment]: # ({ae2663fd-9ab0914d})
Parâmetros comuns de coluna:

|   |   |
|--|--------|
|*Nome*|Insira o nome da coluna.<br>Se deixado em branco, o nome do item do parâmetro *Item* será usado.|
|*Item*|Selecione o item.<br>Observe que os parâmetros de configuração da coluna variam com base no tipo de informação do item selecionado; para mais informações, consulte os parâmetros individuais abaixo.<br>Ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards), apenas [itens configurados no template](/manual/config/templates/template#adding-items-triggers-graphs) podem ser selecionados.|
|*Cor base*|Selecione a cor de fundo da coluna ou a cor de preenchimento se *Exibir* estiver definido como "Barra" ou "Indicadores".<br>Observe que a cor base pode ser substituída por cores de limite ou de destaque.|

[comment]: # ({/ae2663fd-9ab0914d})

[comment]: # ({393bf618-0521f419})
Parâmetros de coluna específicos para itens do tipo numérico:

|   |   |
|--|--------|
|*Exibir*|Selecione como o valor do item deve ser exibido:<br>**Como está** - como texto regular;<br>**Barra** - como barra sólida preenchida com cor;<br>**Indicadores** - como barra segmentada preenchida com cor.|
|*Mín*|Insira o valor mínimo para barra/indicadores.<br>Se deixado em branco, o widget usará o valor mínimo do item.<br>Este parâmetro está disponível apenas quando *Exibir* está definido como "Barra" ou "Indicadores".|
|*Máx*|Insira o valor máximo para barra/indicadores.<br>Se deixado em branco, o widget usará o valor máximo do item.<br>Este parâmetro está disponível apenas quando *Exibir* está definido como "Barra" ou "Indicadores".|
|*Limiares*|Clique em *Adicionar* para adicionar um limiar, selecione uma cor de limiar no seletor de cores e especifique um valor numérico.<br>A lista de limiares será classificada em ordem crescente ao salvar.<br>[Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados. [Mapeamentos de valores](/manual/config/items/mapping) são suportados.|
|*Dados históricos*|Selecione se deseja obter dados do histórico ou das tendências:<br>**Auto** - seleção automática;<br>**Histórico** - obter dados do histórico;<br>**Tendências** - obter dados das tendências.|

[comment]: # ({/393bf618-0521f419})

[comment]: # ({6017d3b5-ff149e25})
Parâmetros de coluna específicos para itens do tipo caractere, texto e log:

|   |   |
|--|--------|
|*Destaques*|Clique em *Adicionar* para adicionar um destaque, selecione uma cor de destaque no seletor de cores e especifique uma expressão regular.<br>A cor selecionada será usada como cor de fundo para os valores do item onde a expressão regular especificada corresponder ao texto.|
|*Exibir*|Selecione como o valor do item deve ser exibido:<br>**Como está** - exatamente como recebido. Quebras de linha são preservadas (desde o Zabbix 7.0.5) se o valor contiver retornos de linha. A quebra de linha é aplicada se o *Layout* estiver definido como "Vertical" e mais de uma coluna estiver configurada;<br>**HTML** - como texto formatado em HTML;<br>**Linha única** - como uma única linha, truncada para um comprimento especificado (1-500 caracteres).<br>Passe o mouse ou clique no valor truncado para abrir um pop-up com o valor completo.|
|*Usar fonte monoespaçada*|Marque esta caixa para exibir o valor do item em fonte monoespaçada (desmarcada por padrão).|
|*Exibir hora local*|Marque esta caixa para exibir a hora local em vez do timestamp na coluna de timestamp.<br>Observe que a caixa *Exibir timestamp* na [configuração avançada](#advanced-configuration) também deve ser marcada.<br>Este parâmetro está disponível apenas para itens do tipo log.|

[comment]: # ({/6017d3b5-ff149e25})

[comment]: # ({cbca6e24-1e4e4d50})
Parâmetros de coluna específicos para itens do tipo binário:

|   |   |
|--|--------|
|*Mostrar miniatura*|Marque esta caixa de seleção para exibir uma miniatura para binários de imagem ou uma opção "Mostrar" para binários que não sejam imagens.<br>Desmarque esta caixa de seleção para exibir uma opção "Mostrar" para todos os valores de itens binários.<br>Passe o mouse ou clique na opção "Mostrar" para abrir uma janela pop-up com o valor do item (imagem ou string Base64).<br>Se o valor do item for uma string vazia, a opção "Mostrar" será exibida; passar o mouse ou clicar nela abrirá um pop-up contendo "String vazia".|

[comment]: # ({/cbca6e24-1e4e4d50})

[comment]: # ({bc1cbb20-7457f7ce})
#### Configuração avançada

As opções de configuração avançada estão disponíveis na seção recolhível *Configuração avançada*:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/item_history_advanced_configuration.png)

|   |   |
|--|--------|
|*Novos valores*|Selecione onde os novos valores do item devem ser adicionados:<br>**Topo** - no topo das colunas;<br>**Fundo** - no final das colunas.|
|*Mostrar data/hora*|Marque esta caixa para exibir a coluna de data/hora (desmarcada por padrão).|
|*Mostrar cabeçalho da coluna*|Selecione a orientação do cabeçalho da coluna:<br>**Desligado** - ocultar o cabeçalho;<br>**Horizontal** - exibir o cabeçalho horizontalmente;<br>**Vertical** - exibir o cabeçalho verticalmente.|
|[*Período de tempo*](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters)|Selecione a fonte de dados para o período de tempo:<br>**Dashboard** - define o [seletor de *Período de tempo*](/manual/web_interface/time_period_selector) como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível (*Gráfico*, *Gráfico (clássico)*, *Protótipo de gráfico*) como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>A [sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>A [sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|

[comment]: # ({/bc1cbb20-7457f7ce})
