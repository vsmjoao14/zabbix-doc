[comment]: # ({373bf889-6fe0d1f1})
# 7 Gauge

[comment]: # ({/373bf889-6fe0d1f1})

[comment]: # ({366d0459-822e017f})
#### Visão geral

O widget de medidor exibe o valor de um único item como um medidor.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge.png){width="600"}

Quando configurado, o widget pode consistir nos seguintes elementos:

-   Descrição do item (por exemplo, "Utilização da CPU", "Velocidade")
-   Valor do item (por exemplo, "30.70", "19.80")
-   Unidades do valor do item (por exemplo, "%", "km/h")
-   Escala do medidor (por exemplo, "0%/100%", "0/100/180/200")
-   Arco do medidor (arco do valor do medidor e arco dos limites do medidor)
-   Ponteiro do medidor

O widget pode ser ajustado visualmente usando as opções de [configuração avançada](#advanced-configuration) para criar uma grande variedade de estilos visuais:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_styles.png){width="600"}

O widget de medidor pode exibir apenas valores numéricos. A exibição de valores binários não é suportada.

Clicar no widget de medidor leva a um gráfico para o item.

[comment]: # ({/366d0459-822e017f})

[comment]: # ({147cee22-3aa15745})
#### Configuração

Para configurar, selecione *Gauge* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_configuration.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Item*|Selecione o item.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para os itens.<br>Este campo possui preenchimento automático, então ao começar a digitar o nome de um item será exibida uma lista suspensa com os itens correspondentes.<br>Observe que você só pode selecionar itens que retornam dados [numéricos](/manual/config/items/item#configuration).|
|*Min*|Insira o valor mínimo do gauge.<br>[Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados. [Mapeamentos de valor](/manual/config/items/mapping) são suportados.|
|*Max*|Insira o valor máximo do gauge.<br>[Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados. [Mapeamentos de valor](/manual/config/items/mapping) são suportados.|
|*Cores*|Selecione a cor no seletor de cores:<br>**Arco de valor** - selecione a cor do arco de valor do gauge;<br>**Fundo do arco** - selecione a cor de fundo do arco de valor do gauge e do arco de limiares do gauge;<br>**Fundo** - selecione a cor de fundo do widget.<br><br>"D" significa a cor padrão, que depende do tema do frontend. Se os [*Limiares*](#advanced-configuration) estiverem definidos, a cor padrão para **Arco de valor** depende da cor do limiar. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|*Mostrar*|Marque a caixa de seleção para exibir o respectivo elemento do gauge - descrição, valor, arco de valor, ponteiro, escala (o valor mínimo e máximo do gauge no início e no final do arco do gauge). Desmarque para ocultar. Pelo menos um elemento deve ser selecionado.<br><br>Observe que o ponteiro e a escala do gauge podem ser exibidos se o arco de valor do gauge ou o arco de limiares do gauge (veja as opções de [configuração avançada](#advanced-configuration)) estiverem exibidos. Observe também que, se o ponteiro do gauge estiver exibido, o valor será colocado sob o ponteiro; se o ponteiro estiver oculto, o valor será alinhado com a parte inferior do arco do gauge.|
|*Substituir host*|Selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Configuração avançada*|Clique no rótulo *Configuração avançada* para exibir as opções de [configuração avançada](#advanced-configuration). É aqui também que você poderá ajustar os elementos do gauge selecionados no campo *Mostrar*.|

[comment]: # ({/147cee22-3aa15745})

[comment]: # ({0ace07fa-139a1aaa})
##### Configuração avançada

As opções de configuração avançada estão disponíveis na seção recolhível *Configuração avançada*:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/gauge_advanced_configuration.png){width="600"}

|   |   |
|--|--------|
|*Ângulo*|Selecione o ângulo do gauge (180° ou 270°).|
|***Descrição***|<|
|*Descrição*|Insira a descrição do item. Esta descrição pode substituir o nome padrão do item.<br>Descrições multilinha são suportadas. É possível uma combinação de texto e macros suportadas.<br>{HOST.\*}, {ITEM.\*}, {INVENTORY.\*} e macros de usuário são suportadas.|
|*Tamanho*|Insira a altura do tamanho da fonte para a descrição do item (em porcentagem, em relação à altura total do widget).|
|*Posição vertical*|Selecione a posição vertical da descrição do item (superior ou inferior, em relação ao arco do gauge).|
|*Negrito*|Marque a caixa de seleção para exibir a descrição do item em negrito.|
|*Cor*|Selecione a cor da descrição do item no seletor de cores.<br>"D" significa a cor padrão, que depende do tema do frontend. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|***Valor***|<|
|*Casas decimais*|Insira o número de casas decimais a serem exibidas com o valor.<br>Esta opção afeta apenas itens que retornam dados [numéricos (float)](/manual/config/items/item#configuration).|
|*Tamanho*|Insira a altura do tamanho da fonte para o valor (em porcentagem, em relação à altura do arco do gauge).|
|*Negrito*|Marque a caixa de seleção para exibir o valor em negrito.|
|*Cor*|Selecione a cor do valor no seletor de cores.<br>"D" significa a cor padrão, que depende do tema do frontend. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|***Unidades***|<|
|*Unidades*|Marque a caixa de seleção para exibir as unidades com o valor do item.<br>Se você inserir um nome de unidade, ele substituirá as unidades definidas na [configuração do item](/manual/config/items/item#configuration).|
|*Tamanho*|Insira a altura do tamanho da fonte para as unidades do item (em porcentagem, em relação à altura do arco do gauge).|
|*Negrito*|Marque a caixa de seleção para exibir as unidades do item em negrito.|
|*Posição*|Selecione a posição das unidades do item (acima, abaixo, antes ou depois, em relação ao valor do item).<br>Esta opção é ignorada para as seguintes [unidades relacionadas ao tempo](/manual/config/items/item#configuration): unixtime, uptime, s.|
|*Cor*|Selecione a cor das unidades do item no seletor de cores.<br>"D" significa a cor padrão, que depende do tema do frontend. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|***Arco de valor***|<|
|*Tamanho do arco*|Insira a altura do tamanho do arco de valor do gauge (em porcentagem, em relação ao raio do arco do gauge).|
|***Agulha***|<|
|*Cor*|Selecione a cor da agulha do gauge no seletor de cores.<br>"D" significa a cor padrão, que depende do tema do frontend. Se *Limiares* estiverem definidos, a cor padrão da agulha depende da cor do limiar. Para retornar à cor padrão, clique no botão *Usar padrão* no seletor de cores.|
|***Escala***|<|
|*Exibir unidades*|Marque a caixa de seleção para exibir as unidades com o valor mínimo e máximo do gauge.|
|*Tamanho*|Insira a altura do tamanho da fonte para o valor mínimo e máximo do gauge (em porcentagem, em relação à altura do arco do gauge).|
|*Casas decimais*|Insira o número de casas decimais a serem exibidas com o valor mínimo e máximo do gauge.<br>Esta opção afeta apenas itens que retornam dados [numéricos (float)](/manual/config/items/item#configuration).|
|***Limiares***|<|
|*Limiares*|Clique em *Adicionar* para adicionar um limiar, selecione uma cor de limiar no seletor de cores e especifique um valor numérico.<br>A lista de limiares será classificada em ordem crescente ao salvar.<br>Observe que as cores configuradas como limiares serão exibidas corretamente apenas para itens numéricos.<br>[Sufixos](/manual/appendix/suffixes) (por exemplo, "1d", "2w", "4K", "8G") são suportados. [Mapeamentos de valores](/manual/config/items/mapping) são suportados.|
|*Exibir rótulos*|Marque a caixa de seleção para exibir os valores dos limiares como rótulos na escala do gauge.|
|*Exibir arco*|Marque a caixa de seleção para exibir o arco de limiares do gauge.|
|*Tamanho do arco*|Insira a altura do tamanho do arco de limiares do gauge (em porcentagem, em relação ao raio do arco do gauge).|

[comment]: # ({/0ace07fa-139a1aaa})

[comment]: # ({ec07930a-c98c271c})
As informações exibidas pelo widget de medidor podem ser baixadas como uma imagem *.png* usando o [menu do widget](/manual/web_interface/frontend_sections/dashboards#widget_menu):

![](../../../../../../assets/pt/manual/web_interface/frontend_sections/dashboards/widgets/gauge_download.png){width="600"}

Uma captura de tela do widget será salva na pasta *Downloads*.

[comment]: # ({/ec07930a-c98c271c})
