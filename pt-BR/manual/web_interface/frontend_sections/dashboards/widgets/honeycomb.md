[comment]: # ({d8592bb6-118a3e1f})
# 12 Honeycomb

[comment]: # ({/d8592bb6-118a3e1f})

[comment]: # ({9bb36397-d207f6a0})
#### Visão geral

O widget honeycomb oferece uma visão geral dinâmica da infraestrutura de rede e recursos monitorados, onde grupos de hosts, como máquinas virtuais e dispositivos de rede, juntamente com seus respectivos items, são representados visualmente como células hexagonais interativas.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb.png){width="450"}

O widget pode ser ajustado visualmente usando as opções de [configuração avançada](#advanced-configuration) para criar uma grande variedade de estilos visuais.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_styles.png){width="450"}

Ao passar o mouse, a célula honeycomb em foco é ampliada para melhor visibilidade.
Clicar em uma célula destaca sua borda até que outra célula seja selecionada.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_mouseover.png){width="450"}

O número de células honeycomb exibidas é limitado pelo tamanho do widget e pelo tamanho mínimo da célula (32 pixels).
Se todas as células não couberem no widget, uma elipse é mostrada como a célula final.

O widget pode ser redimensionado para acomodar mais células.
Ao redimensionar, o tamanho e o posicionamento das células honeycomb são ajustados dinamicamente.
Cada linha no honeycomb manterá uma contagem igual de células, exceto para a última linha se o número total de células não for divisível pela contagem de células da linha.

[comment]: # ({/9bb36397-d207f6a0})

[comment]: # ({a69bbaba-252a1a1b})
#### Configuração

Para configurar, selecione *Honeycomb* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_configuration.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione grupos de hosts.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é auto-completável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Selecionar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados; se nenhum grupo de hosts for selecionado, o widget exibirá todos os grupos de hosts contendo hosts com items que correspondam ao *Padrão de item* selecionado (veja abaixo).<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione hosts.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é auto-completável, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for selecionado, o widget exibirá todos os hosts com items que correspondam ao *Padrão de item* selecionado (veja abaixo).<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags de host*|Especifique tags para limitar o número de hosts exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas.<br>A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Padrões de item*|Digite padrões de item ou selecione items existentes como padrões de item. Os dados dos items que correspondam aos padrões inseridos ou selecionados serão exibidos no honeycomb. O parâmetro *Padrões de item* é obrigatório.<br><br>Padrões com curingas podem ser usados para seleção (por exemplo, `*` retornará items que correspondam a zero ou mais caracteres; `Zabbix*` retornará items que comecem com "Zabbix").<br>Para especificar um padrão curinga, digite a string manualmente e pressione *Enter*. Ao começar a digitar, uma lista suspensa mostrará os items correspondentes limitados aos pertencentes aos *Hosts* selecionados ou hosts dentro dos *Grupos de hosts* selecionados, se houver. O símbolo curinga é sempre interpretado, portanto, não é possível adicionar, por exemplo, um item chamado *item\** individualmente, se houver outros items correspondentes (por exemplo, item2, item3).<br><br>Ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards), este parâmetro permite selecionar apenas [items configurados no template](/manual/config/templates/template#adding-items-triggers-graphs).|
|*Tags de item*|Especifique tags para limitar o número de items exibidos no widget. Para mais informações, veja *Tags de host* acima.|
|*Exibir hosts em manutenção*|Marque esta caixa para exibir hosts em manutenção (neste caso, o ícone de manutenção será exibido ao lado do nome do host).<br>Este parâmetro é rotulado como *Exibir dados em manutenção* ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Exibir*|Marque esta caixa para exibir o respectivo elemento da célula do honeycomb - rótulo primário, rótulo secundário.<br>Pelo menos um elemento deve ser selecionado.|
|*Configuração avançada*|Clique no rótulo *Configuração avançada* para exibir as opções de [configuração avançada](#advanced-configuration).|

[comment]: # ({/a69bbaba-252a1a1b})

[comment]: # ({de9f5713-0c7729e9})
##### Configuração avançada

As opções de configuração avançada estão disponíveis na seção recolhível *Configuração avançada* e apenas para os elementos selecionados no campo *Mostrar* (veja acima) e para a cor de fundo ou limites para células honeycomb.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_advanced_configuration.png){width="600"}

|   |   |
|--|--------|
|***Rótulo primário/secundário***|<|
|*Tipo*|Selecione o tipo de rótulo:<br>**Texto** - o rótulo exibirá o texto especificado no parâmetro *Texto*;<br>**Valor** - o rótulo exibirá o valor do item com casas decimais conforme especificado no parâmetro *Casas decimais*.|
|*Texto*|Digite o texto do rótulo. Este texto pode substituir o nome padrão do item.<br>Texto multilinha é suportado. Uma combinação de texto e [macros suportadas](/manual/appendix/macros/supported_by_location) é possível.<br>{HOST.\*}, {ITEM.\*}, {INVENTORY.\*} e [macros de usuário](/manual/appendix/macros/supported_by_location_user#other-locations) são suportadas.<br>As células honeycomb são ordenadas alfabeticamente pelo nome do host e, dentro de cada host, pelo nome do item.<br>Este parâmetro está disponível se *Tipo* estiver definido como "Texto".|
|*Casas decimais*|Digite o número de casas decimais a serem exibidas com o valor.<br>Este parâmetro está disponível se *Tipo* estiver definido como "Valor" e afeta apenas itens que retornam dados [numéricos (float)](/manual/config/items/item#configuration).|
|*Tamanho*|Selecione o tamanho do rótulo:<br>**Auto** - usar tamanho de rótulo ajustado automaticamente;<br>**Personalizado** - insira um tamanho de rótulo personalizado (em porcentagem, relativo ao tamanho da célula honeycomb).<br>Observe que rótulos que não cabem no tamanho da célula honeycomb são truncados.|
|*Negrito*|Marque a caixa de seleção para exibir as unidades do item em negrito.|
|*Cor*|Selecione a cor das unidades do item no seletor de cores.<br>"D" significa a cor padrão, que depende do tema do frontend. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|***Unidades***|<|
|*Unidades*|Marque a caixa de seleção para exibir as unidades com o valor do item.<br>Se você inserir um nome de unidade, ele substituirá as unidades definidas na [configuração do item](/manual/config/items/item#configuration).<br>Este parâmetro está disponível se *Tipo* estiver definido como "Texto".|
|*Posição*|Selecione a posição das unidades do item (antes ou depois do valor do item).<br>Este parâmetro é ignorado para as seguintes [unidades relacionadas ao tempo](/manual/config/items/item#configuration): unixtime, uptime, s.<br>Este parâmetro está disponível se *Tipo* estiver definido como "Texto".|
|***Cor de fundo***|<|
|*Cor de fundo*|Selecione a cor de fundo das células honeycomb no seletor de cores.<br>"D" significa a cor padrão, que depende do tema do frontend. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|***Limites***|<|
|*Interpolação de cor*|Marque a caixa de seleção para ativar a transição suave entre as cores dos limites para as células honeycomb.<br>Este parâmetro está disponível se dois ou mais limites forem definidos.|
|*Limite*|Clique em *Adicionar* para adicionar um limite, selecione uma cor de limite no seletor de cores e especifique um valor numérico.<br>A lista de limites será classificada em ordem crescente ao salvar.<br>Observe que as cores configuradas como limites serão exibidas corretamente apenas para itens numéricos.<br>[Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados. [Mapeamentos de valor](/manual/config/items/mapping) são suportados.|

[comment]: # ({/de9f5713-0c7729e9})

[comment]: # ({7fd6bba5-cfae3e46})
As informações exibidas pelo widget honeycomb podem ser baixadas como uma imagem *.png* usando o [menu do widget](/manual/web_interface/frontend_sections/dashboards#widget_menu):

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/honeycomb_download.png){width="600"}

Uma captura de tela do widget será salva na pasta *Downloads*.

[comment]: # ({/7fd6bba5-cfae3e46})
