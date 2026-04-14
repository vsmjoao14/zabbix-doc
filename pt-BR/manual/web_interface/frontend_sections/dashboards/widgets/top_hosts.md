[comment]: # ({95e690e3-11ceac39})
# 26 Principais hosts

[comment]: # ({/95e690e3-11ceac39})

[comment]: # ({fe1e600b-00820133})
#### Visão geral

Este widget fornece uma maneira de criar tabelas personalizadas para exibir a situação dos dados,
permitindo exibir relatórios do tipo *Top N* e relatórios de barra de progresso úteis para planejamento de capacidade.

O número máximo de hosts que podem ser exibidos é 1000 (100 antes do Zabbix 7.0.6).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts.png){width="600"}

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts2.png){width="600"}

[comment]: # ({/fe1e600b-00820133})

[comment]: # ({952bb455-1a44cc5c})
#### Configuração

Para configurar, selecione *Top hosts* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts.1.png){width="600"}

[comment]: # ({/952bb455-1a44cc5c})

[comment]: # ({90aa5f46-de161855})
Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione os grupos de hosts a serem exibidos no widget.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa com os grupos correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione os hosts a serem exibidos no widget.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um host, será exibida uma lista suspensa com os hosts correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags de host*|Especifique tags para limitar o número de hosts exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Exibir hosts em manutenção*|Marque esta caixa para que os hosts em manutenção também sejam exibidos (neste caso, o ícone de manutenção será mostrado ao lado do nome do host). Desmarcado por padrão.|
|*Colunas*|Adicione [colunas](#column-configuration) de dados para exibição.<br>A ordem das colunas determina sua exibição da esquerda para a direita.<br>As colunas podem ser reordenadas arrastando para cima e para baixo pela alça antes do nome da coluna.|
|*Ordenar por*|Especifique a coluna da lista de *Colunas* definida para usar na ordenação *Top N* ou *Bottom N*.|
|*Ordem*|Especifique a ordenação das linhas:<br>**Top N** - em ordem decrescente de acordo com o valor agregado de *Ordenar por*;<br>**Bottom N** - em ordem crescente de acordo com o valor agregado de *Ordenar por*.|
|*Limite de hosts*|Número de linhas de hosts a serem exibidas (1-1000; 1-100 antes do Zabbix 7.0.6).<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/90aa5f46-de161855})

[comment]: # ({5013aa3c-54c7e604})
##### Configuração de colunas

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/top_hosts.2.png){width="600"}

[comment]: # ({/5013aa3c-54c7e604})

[comment]: # ({d886dabc-ded10671})
Parâmetros comuns da coluna:

|   |   |
|--|--------|
|*Nome*|Nome da coluna.|
|*Dados*|Tipo de dado a ser exibido na coluna:<br>**Valor do item** - valor do item especificado;<br>**Nome do host** - nome do host;<br>**Texto** - string de texto estática.|
|*Cor base*|Cor de fundo da coluna; cor de preenchimento se os *Valores do item* forem exibidos como barra/indicadores.<br>Para os *Valores do item*, a cor padrão pode ser substituída por uma cor personalizada, se o valor do item ultrapassar um dos limites especificados.|

[comment]: # ({/d886dabc-ded10671})

[comment]: # ({bb2cab57-c994be1c})
Parâmetros específicos para colunas de valor de item:

|   |   |
|--|--------|
|*Item*|Selecione um item; seu nome é usado para corresponder e exibir itens com o mesmo nome em todos os hosts selecionados. Se um host tiver vários desses itens, o widget exibirá o item cuja chave vier primeiro em ordem alfabética (por exemplo, *CPU utilization* com a chave `proc.cpu.util` em vez de `system.cpu.util`).<br>Ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards), somente [itens configurados no template](/manual/config/templates/template#adding-items-triggers-graphs) podem ser selecionados.<br>A seleção de itens com valores binários não é suportada.|
|*Display*|Defina como o valor deve ser exibido:<br>**As is** - como texto normal;<br>**Bar** - como uma barra sólida preenchida com cor;<br>**Indicators** - como uma barra segmentada preenchida com cor.<br><br>Observe que somente itens numéricos podem ser exibidos nesta coluna se esta configuração não for "as is".|
|*Min*|Valor mínimo para barra/indicadores.|
|*Max*|Valor máximo para barra/indicadores.|
|*Thresholds*|Especifique valores de limite nos quais a cor de fundo/preenchimento deve mudar.<br>A lista será ordenada em ordem crescente ao salvar.<br>Observe que somente itens numéricos podem ser exibidos nesta coluna se limites forem usados.|
|*Decimal places*|Especifique quantas casas decimais serão exibidas com o valor.<br>Esta configuração se aplica somente a dados numéricos.|
|*Aggregation function*|Especifique qual função de agregação usar dentro do *Time period* selecionado:<br>**min** - exibir o menor valor;<br>**max** - exibir o maior valor;<br>**avg** - exibir o valor médio;<br>**count** - exibir a contagem de valores;<br>**sum** - exibir a soma dos valores;<br>**first** - exibir o primeiro valor;<br>**last** - exibir o último valor.<br>Se **not used** for selecionado, o valor mais recente será exibido (sem agregação).<br><br>A agregação permite exibir um valor agregado para o intervalo escolhido (5 minutos, uma hora, um dia), em vez do valor mais recente.<br>Somente dados numéricos podem ser exibidos para *min*, *max*, *avg* e *sum*. Para *count*, dados não numéricos serão convertidos em numéricos.|
|*Time period*|Especifique o período de tempo a ser usado para agregar valores:<br>**Dashboard** - usar o período de tempo do dashboard;<br>**Widget** - usar o período de tempo do widget especificado;<br>**Custom** - usar um período de tempo personalizado.<br>Este parâmetro não será exibido se *Aggregation function* estiver definido como "not used". |
|*Widget*|Selecione o widget.<br>Este parâmetro será exibido somente se *Time period* estiver definido como "Widget".|
|*From*|Selecione o período de tempo inicial (valor padrão `now-1h`). Consulte a [sintaxe de tempo relativo](/manual/web_interface/time_period_selector).<br>Este parâmetro será exibido somente se *Time period* estiver definido como "Custom".|
|*To*|Selecione o período de tempo final (valor padrão `now`). Consulte a [sintaxe de tempo relativo](/manual/web_interface/time_period_selector).<br>Este parâmetro será exibido somente se *Time period* estiver definido como "Custom".|
|*History data*|Obtenha dados do histórico ou de tendências:<br>**Auto** - seleção automática;<br>**History** - obter dados do histórico;<br>**Trends** - obter dados de tendências.<br>Esta configuração se aplica somente a dados numéricos. Dados não numéricos sempre serão obtidos do histórico.|

[comment]: # ({/bb2cab57-c994be1c})

[comment]: # ({8451ec79-b7e22215})
Parâmetros específicos para colunas de texto:

|   |   |
|--|--------|
|*Texto*|Insira a string a ser exibida.<br>Pode conter macros de host e inventário [macros](/manual/appendix/macros/supported_by_location).|

[comment]: # ({/8451ec79-b7e22215})
