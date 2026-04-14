[comment]: # ({5954ce5d-5954ce5d})
# 2 Elementos do grupo de hosts

[comment]: # ({/5954ce5d-5954ce5d})

[comment]: # ({00017d0d-134d1a9e})
#### Visão geral

Esta seção explica como adicionar um elemento do tipo [*Grupo de hosts*](/manual/config/hosts/host_groups) ao configurar um [mapa de rede](/manual/config/visualization/maps/map).

[comment]: # ({/00017d0d-134d1a9e})

[comment]: # ({5053ceb8-cc7d692a})
#### Configuração

![](../../../../../assets/en/manual/config/visualization/maps/map_host_group.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Esta tabela consiste em parâmetros típicos para o tipo de elemento *Grupo de hosts*:

|Parâmetro|Descrição|
|--|--------|
|*Tipo*|Selecione o tipo do elemento:<br>**Grupo de hosts** - Ícone representando o status de todos os triggers de todos os hosts pertencentes ao grupo selecionado.|
|*Mostrar*|Opções de exibição:<br>**Grupo de hosts** - Selecionando esta opção resultará em um único ícone exibindo informações correspondentes sobre o determinado grupo de hosts.<br>**Elementos do grupo de hosts** - Selecionando esta opção resultará em vários ícones exibindo informações correspondentes sobre cada elemento individual (host) do determinado grupo de hosts.|
|*Tipo de área*|Esta configuração está disponível se *Mostrar* estiver definido como *Elementos do grupo de hosts*:<br>**Ajustar ao mapa** - Todos os elementos do grupo de hosts são igualmente posicionados dentro do mapa.<br>**Tamanho personalizado** - Uma configuração manual da área do mapa para todos os elementos do grupo de hosts a serem exibidos.|
|*Tamanho da área*|Esta configuração está disponível se *Tipo de área* estiver definido como *Tamanho personalizado*:<br>**Largura** - Valor em pixels para especificar a largura da área do mapa.<br>**Altura** - Valor em pixels para especificar a altura da área do mapa.|
|*Algoritmo de posicionamento*|**Grade** - Única opção disponível para exibir todos os elementos do grupo de hosts.|
|*Rótulo*|Rótulo do ícone, qualquer string.<br>[Macros](/manual/config/macros) e strings multilinha podem ser usadas em rótulos.<br>Se o tipo do elemento do mapa for *Grupo de hosts*, especificar certas macros tem impacto na visualização do mapa, exibindo informações correspondentes sobre cada host individual. Por exemplo, se a macro [{HOST.IP}](/manual/appendix/macros/supported_by_location#hosts) for usada, a visualização de edição do mapa exibirá apenas a macro {HOST.IP} em si, enquanto a visualização do mapa incluirá e exibirá o endereço IP exclusivo de cada host.|

[comment]: # ({/5053ceb8-cc7d692a})

[comment]: # ({83ccaf8c-a843184c})
#### Visualizando elementos de grupos de hosts

Esta opção está disponível se a opção *Elementos do grupo de hosts* for escolhida. 
Ao selecionar *Elementos do grupo de hosts* como a opção *mostrar*, você verá inicialmente apenas um ícone para o grupo de hosts. 
No entanto, ao salvar o mapa e depois ir para a visualização do mapa, você verá que o mapa inclui todos os elementos (hosts) do determinado grupo de hosts:

|Visualização de edição do mapa|Visualização do mapa|
|-----------------------------|--------------------|
|![](../../../../../assets/en/manual/config/visualization/maps/map_host_group_conf.png){width="450"}|![](../../../../../assets/en/manual/config/visualization/maps/map_host_group_view.png){width="450"}|

Observe como a macro [{HOST.HOST}](/manual/appendix/macros/supported_by_location#hosts) é usada. 
Na edição do mapa, o nome da macro não é resolvido, enquanto na visualização do mapa todos os nomes únicos dos hosts são exibidos.

[comment]: # ({/83ccaf8c-a843184c})
