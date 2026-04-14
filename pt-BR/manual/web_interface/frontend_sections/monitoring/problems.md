[comment]: # ({dc916958-621a60b9})
# 1 Problemas

[comment]: # ({/dc916958-621a60b9})

[comment]: # ({bbca5692-d98c719a})
#### Visão geral

Em *Monitoramento > Problemas* você pode ver quais problemas você tem atualmente.
Problemas são aqueles triggers que estão no estado "Problema".

Por padrão, todos os novos problemas são classificados como problemas de causa.
É possível reclassificar manualmente certos problemas como problemas de sintoma do problema de causa.
Para mais detalhes, veja [eventos de causa e sintoma](/manual/web_interface/frontend_sections/monitoring/problems/cause_and_symptom).

![](../../../../../assets/pt_br/manual/web_interface/problems.png){width="600"}

|Coluna|Descrição|
|--|--------|
|*Checkbox*|Checkboxes para seleção de problemas são exibidos.<br>Ícones, ao lado das checkboxes, têm o seguinte significado:<br>![icon\_number.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_number.png) - o número de eventos de sintoma para o problema de causa;<br>![icon\_expand.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_expand.png) - expandir para mostrar eventos de sintoma;<br>![icon\_collapse.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_collapse.png) - recolher para ocultar eventos de sintoma;<br>![icon\_symptom.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_symptom.png) - este é um evento de sintoma.|
|*Hora*|A hora de início do problema é exibida.|
|*Gravidade*|A gravidade do problema é exibida.<br>A gravidade do problema é originalmente baseada na gravidade do trigger subjacente, no entanto, após o evento ter ocorrido, ela pode ser atualizada usando a tela *Atualizar problema* [tela](/manual/acknowledgment#updating_problems). A cor da gravidade do problema é usada como fundo da célula durante o tempo do problema.|
|*Hora de recuperação*|A hora de resolução do problema é exibida.|
|*Status*|O status do problema é exibido:<br>**Problema** - problema não resolvido<br>**Resolvido** - problema recentemente resolvido. Você pode ocultar problemas recentemente resolvidos usando o filtro.<br>Problemas novos e recentemente resolvidos piscam por 2 minutos. Problemas resolvidos são exibidos por 5 minutos no total. Ambos os valores são configuráveis em *Administração* > *Geral* > *[Opções de exibição de triggers](/manual/web_interface/frontend_sections/administration/general#trigger-displaying-options)*.|
|*Info*|Um ícone de informação verde é exibido se um problema for fechado por correlação global ou manualmente ao atualizar o problema. Passar o mouse sobre o ícone exibirá mais detalhes:<br>![info.png](../../../../../assets/en/manual/web_interface/info.png)<br>O seguinte ícone é exibido se um problema suprimido estiver sendo mostrado (veja a opção *Mostrar problemas suprimidos* no filtro). Passar o mouse sobre o ícone exibirá mais detalhes:<br>![](../../../../../assets/en/manual/web_interface/info_suppressed2.png)|
|*Host*|O host do problema é exibido. <br>Clicar no nome do host abre o [menu do host](/manual/web_interface/menu/host_menu).|
|*Problema*|O nome do problema é exibido.<br>O nome do problema é baseado no nome do trigger subjacente.<br>Macros no nome do trigger são resolvidas no momento em que o problema ocorre e os valores resolvidos não são mais atualizados.<br>*Nota* que é possível anexar ao nome do problema [dados operacionais](#operational_data_of_problems) mostrando alguns valores recentes de item.<br>Clicar no nome do problema abre o [menu de evento](/manual/web_interface/menu/event_menu).<br>Passe o mouse sobre o ícone ![](../../../../../assets/en/manual/web_interface/item_description_icon.png) após o nome do problema para exibir a descrição do trigger (para aqueles problemas que a possuem).|
|*Dados operacionais*|[Dados operacionais](#operational_data_of_problems) são exibidos contendo os valores mais recentes dos itens.<br>Dados operacionais podem ser uma combinação de texto e macros de valor de item se configurados em nível de trigger. Se nenhum dado operacional for configurado em nível de trigger, os valores mais recentes de todos os itens da expressão são exibidos.<br>Esta coluna só é exibida se *Separadamente* for selecionado para *Mostrar dados operacionais* no filtro.|
|*Duração*|A duração do problema é exibida.<br>Veja também: [Duração negativa do problema](#negative_problem_duration)|
|*Atualizar*|Clique no link *Atualizar* para ir para a tela de [atualização do problema](/manual/acknowledgment#updating_problems), onde várias ações podem ser tomadas sobre o problema, incluindo comentar e reconhecer o problema.|
|*Ações*|O histórico de atividades sobre o problema é exibido usando ícones simbólicos:<br>![icon\_acknowledged\_green.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_acknowledged_green.png) - o problema foi reconhecido. Este ícone é sempre exibido primeiro.<br>![icon\_comment.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_comment.png) - comentários foram feitos. O número de comentários também é exibido.<br>![icon\_sev\_up1.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_sev_up1.png) - a gravidade do problema foi aumentada (por exemplo, Informação → Aviso).<br>![icon\_sev\_down1.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_sev_down1.png) - a gravidade do problema foi reduzida (por exemplo, Aviso → Informação).<br>![icon\_severity\_back.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_severity_back.png) - a gravidade do problema foi alterada, mas retornou ao nível original (por exemplo, Aviso → Informação → Aviso).<br>![icon\_suppression.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_suppression.png) - o problema foi suprimido.<br>![icon\_unsuppressed.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_unsuppressed.png) - o problema foi dessuprimido.<br>![icon\_actions.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_actions.png) - ações foram tomadas. O número de ações também é exibido.<br>![icon\_actions\_progress1.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_actions_progress1.png) - ações foram tomadas, pelo menos uma está em andamento. O número de ações também é exibido.<br>![icon\_actions\_failed.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_actions_failed.png) - ações foram tomadas, pelo menos uma falhou. O número de ações também é exibido.<br>Ao passar o mouse sobre os ícones, pop-ups com detalhes sobre a atividade são exibidos. Veja [visualizando detalhes](#viewing-details) para saber mais sobre os ícones usados no pop-up para ações tomadas.|
|*Tags*|[Tags](/manual/config/tagging) são exibidas (se houver).<br>Além disso, tags de um sistema externo de tickets também podem ser exibidas (veja a opção *Processar tags* ao configurar [webhooks](/manual/config/notifications/media/webhook)).|

[comment]: # ({/bbca5692-d98c719a})

[comment]: # ({6b1afa9b-8fa0f11a})
#### Dados operacionais de problemas

É possível exibir dados operacionais para problemas atuais, ou seja, os valores mais recentes dos items em oposição aos valores dos items no momento do problema.

A exibição dos dados operacionais pode ser configurada no filtro de *Monitoramento* > *Problemas* ou na configuração do respectivo [widget do dashboard](/manual/web_interface/frontend_sections/dashboards/widgets/problems), selecionando uma das três opções:

-   *Nenhum* - nenhum dado operacional é exibido
-   *Separadamente* - os dados operacionais são exibidos em uma coluna separada

![](../../../../../assets/pt/manual/web_interface/frontend_sections/monitoring/problem_live_data_b0.png){width="600"}

-   *Com o nome do problema* - os dados operacionais são anexados ao nome do problema e entre parênteses.
Os dados operacionais são anexados ao nome do problema apenas se o campo *Dados operacionais* não estiver vazio na configuração do trigger.

![](../../../../../assets/pt/manual/web_interface/frontend_sections/monitoring/problem_live_data_a0.png){width="600"}

O conteúdo dos dados operacionais pode ser configurado em cada [trigger](/manual/config/triggers/trigger), no campo *Dados operacionais*.
Este campo aceita uma string arbitrária com macros, mais importante, a macro `{ITEM.LASTVALUE<1-9>}`.

`{ITEM.LASTVALUE<1-9>}` neste campo sempre será resolvido para os valores mais recentes dos items na expressão do trigger.
`{ITEM.VALUE<1-9>}` neste campo será resolvido para os valores dos items no momento da mudança de status do trigger (ou seja, mudança para problema, mudança para OK, sendo fechado manualmente por um usuário ou sendo fechado por correlação).

Observe que fechar o problema manualmente não produz um novo valor, portanto, o valor resolvido de `{ITEM.LASTVALUE<1-9>}` ou `{ITEM.VALUE<1-9>}` ainda mostrará o valor do momento do problema.

`{ITEM.LASTVALUE<1-9>}` ou `{ITEM.VALUE<1-9>}` será resolvido como \*UNKNOWN\* se o valor mais recente do histórico tiver sido coletado há mais tempo do que o período definido em *Período máximo de exibição do histórico* (veja *[Administração > Geral](/manual/web_interface/frontend_sections/administration/general#gui)*).

[comment]: # ({/6b1afa9b-8fa0f11a})

[comment]: # ({1d194abe-1848ebdc})
#### Duração negativa do problema

Na verdade, é possível em algumas situações comuns ter uma duração negativa do problema, ou seja, quando o tempo de resolução do problema é anterior ao tempo de criação do problema, por exemplo:

-   Se algum host for monitorado por proxy e ocorrer um erro de rede, levando a nenhum dado recebido do proxy por um tempo, o trigger nodata(/host/key) será disparado pelo server.
Quando a conexão for restaurada, o server receberá dados do item do proxy com um tempo do passado.
Então, o problema nodata(/host/key) será resolvido e terá uma duração negativa do problema;
-   Quando os dados do item que resolvem o evento do problema são enviados pelo Zabbix sender e contêm um timestamp anterior ao tempo de criação do problema, uma duração negativa do problema também será exibida.

::: noteclassic
A duração negativa do problema não afeta o [cálculo de SLA](/manual/it_services) ou o [Relatório de disponibilidade](/manual/web_interface/frontend_sections/reports/availability) de um trigger específico de forma alguma; ela não reduz nem expande o tempo do problema.
:::

[comment]: # ({/1d194abe-1848ebdc})

[comment]: # ({eabc6421-462c4f50})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Atualização em massa* - atualiza os problemas selecionados navegando até a tela de [atualização de problemas](/manual/acknowledgment#updating_problems)

Para usar esta opção, marque as caixas de seleção antes dos respectivos problemas e clique no botão *Atualização em massa*.

[comment]: # ({/eabc6421-462c4f50})

[comment]: # ({ad2fb98c-eaadfbbc})
##### Botões

O botão à direita oferece a seguinte opção:

|   |   |
|--|--------|
|![](../../../../../assets/en/manual/web_interface/button_csv.png)|Exportar o conteúdo de todas as páginas para um arquivo CSV.|

Os botões do modo de visualização, sendo comuns a todas as seções, estão descritos na página [Monitoramento](/manual/web_interface/frontend_sections/monitoring#view_mode_buttons).

[comment]: # ({/ad2fb98c-eaadfbbc})

[comment]: # ({abde9130-5dda91fc})
#### Usando o filtro

Você pode usar o filtro para exibir apenas os problemas do seu interesse.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O filtro está localizado acima da tabela.
As configurações de filtro favoritas podem ser salvas como abas e, em seguida, acessadas rapidamente clicando nas [abas acima do filtro](/manual/web_interface/frontend_sections/monitoring/problems#tabs_for_favorite_filters).

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/problem_filter.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Exibir*|Filtrar por status do problema:<br>**Problemas recentes** - problemas não resolvidos e recentemente resolvidos são exibidos (padrão)<br>**Problemas** - apenas problemas não resolvidos são exibidos<br>**Histórico** - o histórico de todos os eventos é exibido|
|*Grupos de hosts*|Filtrar por um ou mais grupos de hosts.<br>Ao especificar um grupo de hosts pai, todos os grupos de hosts aninhados são implicitamente selecionados.|
|*Hosts*|Filtrar por um ou mais hosts.|
|*Triggers*|Filtrar por um ou mais triggers.|
|*Problema*|Filtrar por nome do problema.|
|*Gravidade*|Filtrar por gravidade do trigger (problema).|
|*Idade menor que*|Filtrar por quanto tempo o problema existe.|
|*Exibir sintomas*|Marque a caixa de seleção para exibir em sua própria linha os problemas classificados como sintomas.|
|*Exibir problemas suprimidos*|Marque a caixa de seleção para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host ou à [supressão de problema](/manual/acknowledgment/suppression) individual.|
|*Status de reconhecimento*|Filtrar para exibir todos os problemas, apenas problemas não reconhecidos ou apenas problemas reconhecidos. Marque a caixa de seleção adicional para filtrar apenas os problemas já reconhecidos por você.|
|*Inventário do host*|Filtrar por tipo e valor de inventário.|
|*Tags*|Filtrar por nome e valor da [tag de evento](/manual/config/tagging). É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Contém** - inclui os nomes de tags especificados cujos valores de tag contenham a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>**Não existe** - exclui os nomes de tags especificados<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas)<br>**Não contém** - exclui os nomes de tags especificados cujos valores de tag contenham a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas)<br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou<br>**Ou** - basta que uma condição seja atendida<br>Quando filtradas, as tags especificadas aqui serão exibidas primeiro com o problema, a menos que sejam substituídas pela lista *Prioridade de exibição da tag* (veja abaixo).|
|*Exibir tags*|Selecione o número de tags exibidas:<br>**Nenhuma** - nenhuma coluna *Tags* em *Monitoramento > Problemas*<br>**1** - a coluna *Tags* contém uma tag<br>**2** - a coluna *Tags* contém duas tags<br>**3** - a coluna *Tags* contém três tags<br>Para ver todas as tags do problema, passe o mouse sobre o ícone de três pontos.|
|*Nome da tag*|Selecione o modo de exibição do nome da tag:<br>**Completo** - nomes e valores das tags são exibidos por completo<br>**Abreviado** - nomes das tags são abreviados para 3 símbolos; valores das tags são exibidos por completo<br>**Nenhum** - apenas os valores das tags são exibidos; sem nomes|
|*Prioridade de exibição da tag*|Informe a prioridade de exibição da tag para um problema, como uma lista de tags separadas por vírgula (por exemplo: `cliente,escopo,componente`). Devem ser usados apenas os nomes das tags, sem valores. As tags desta lista sempre serão exibidas primeiro, substituindo a ordenação natural por ordem alfabética.|
|*Exibir dados operacionais*|Selecione o modo de exibição dos [dados operacionais](#operational_data_of_problems):<br>**Nenhum** - nenhum dado operacional é exibido<br>**Separadamente** - os dados operacionais são exibidos em uma coluna separada<br>**Com o nome do problema** - adiciona os dados operacionais ao nome do problema, usando parênteses para os dados operacionais|
|*Visualização compacta*|Marque a caixa de seleção para habilitar a visualização compacta.|
|*Exibir detalhes*|Marque a caixa de seleção para exibir as expressões de trigger subjacentes dos problemas. Desabilitado se a caixa de seleção *Visualização compacta* estiver marcada.|
|*Exibir linha do tempo*|Marque a caixa de seleção para exibir a linha do tempo visual e o agrupamento. Desabilitado se a caixa de seleção *Visualização compacta* estiver marcada.|
|*Destacar linha inteira*|Marque a caixa de seleção para destacar a linha completa para problemas não resolvidos. A cor da gravidade do problema é usada para destacar.<br>*Destacar linha inteira* não está disponível nos temas de alto contraste.<br><br>Para versões do Zabbix anteriores à 7.0.19, esta opção é suportada apenas quando a caixa de seleção *Visualização compacta* está marcada nos temas padrão azul e escuro.|

[comment]: # ({/abde9130-5dda91fc})

[comment]: # ({74d101cb-6c375926})
##### Abas para filtros favoritos

Conjuntos de parâmetros de filtro usados com frequência podem ser salvos em abas.

Para salvar um novo conjunto de parâmetros de filtro, abra a aba principal, configure as configurações do filtro e pressione o botão *Salvar como*.
Em uma nova janela pop-up, defina as *Propriedades do filtro*.

![problem\_filter0.png](../../../../../assets/pt/manual/web_interface/filter_properties.png)

|Parâmetro|Descrição|
|--|--------|
|*Nome*|O nome do filtro a ser exibido na lista de abas.|
|*Mostrar número de registros*|Marque se deseja que o número de problemas seja exibido ao lado do nome da aba.|
|*Substituir seletor de período de tempo*|Marque para definir um período de tempo padrão específico para este conjunto de filtros. Se definido, você só poderá alterar o período de tempo para esta aba atualizando as configurações do filtro. Para abas sem um período de tempo personalizado, o intervalo de tempo pode ser alterado pressionando o botão seletor de tempo no canto superior direito (o nome do botão depende do intervalo de tempo selecionado: Esta semana, Últimos 30 minutos, Ontem, etc.).<br>Esta opção está disponível apenas para filtros em *Monitoramento > Problemas*.|
|*De/Até*|Início e fim do [período de tempo](/manual/web_interface/time_period_selector) na sintaxe absoluta (`Y-m-d H:i:s`) ou relativa (`now-1d`). Disponível se *Definir período de tempo personalizado* estiver marcado.|

Quando salvo, o filtro é criado como uma aba de filtro nomeada e imediatamente ativada.

Para editar as propriedades do filtro de um filtro existente, pressione o símbolo de engrenagem ao lado do nome da aba ativa.

![problem\_filter2.png](../../../../../assets/pt/manual/web_interface/filter_properties_link.png)

Notas:

-   Para ocultar a área do filtro, clique no nome da aba atual.
Clique novamente no nome da aba ativa para abrir a área do filtro novamente.
-   A navegação por teclado é suportada: use as setas para alternar entre as abas, pressione *Enter* para abrir.
-   Os botões esquerdo/direito acima do filtro podem ser usados para alternar entre os filtros salvos. Alternativamente, o botão apontando para baixo abre um menu suspenso com todos os filtros salvos e você pode clicar no que precisa.
-   As abas de filtro podem ser reorganizadas arrastando e soltando.
-   Se as configurações de um filtro salvo foram alteradas (mas não salvas), um ponto verde é exibido após o nome do filtro.
Para atualizar o filtro de acordo com as novas configurações, clique no botão *Atualizar*, que é exibido no lugar do botão *Salvar como*.
-   As configurações atuais do filtro são lembradas no perfil do usuário.
Quando o usuário abrir a página novamente, as configurações do filtro permanecerão as mesmas.

::: noteclassic
Para compartilhar filtros, copie e envie para outros a URL de um filtro ativo.
Após abrir esta URL, outros usuários poderão salvar este conjunto de parâmetros como um filtro permanente em sua conta Zabbix.<br>
Veja também: [Parâmetros de página](/manual/web_interface/page_parameters).
:::

[comment]: # ({/74d101cb-6c375926})

[comment]: # ({31096802-75aa326d})
##### Botões de filtro

|   |   |
|--|--------|
|![filter\_apply.png](../../../../../assets/en/manual/web_interface/filter_apply.png)|Aplicar os critérios de filtragem especificados (sem salvar).|
|![filter\_reset.png](../../../../../assets/en/manual/web_interface/filter_reset.png)|Redefinir o filtro atual e retornar aos parâmetros salvos da aba atual. Na aba principal, isso limpará o filtro.|
|![filter\_save\_as.png](../../../../../assets/en/manual/web_interface/filter_save_as.png)|Salvar os parâmetros atuais do filtro em uma nova aba. Disponível apenas na aba principal.|
|![filter\_update.png](../../../../../assets/en/manual/web_interface/filter_update.png)|Substituir os parâmetros da aba pelos parâmetros especificados atualmente. Não disponível na aba principal.|

[comment]: # ({/31096802-75aa326d})

[comment]: # ({bb42221b-bd839887})
#### Visualizando detalhes

Os horários de início e recuperação do problema em *Monitoramento > Problemas* são links.
Clicando neles, mais detalhes do evento são exibidos.

![](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/event_details.png){width="600"}

Observe que a gravidade do problema pode ser diferente para o trigger e para o evento do problema - se ela tiver sido atualizada para o evento do problema usando a [tela](/manual/acknowledgment#updating_problems) *Atualizar problema*.

Na lista de ações, os seguintes ícones são usados para indicar o tipo de atividade:

-   ![icon\_generated.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_generated.png) - evento de problema gerado
-   ![icon\_message.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_message.png) - mensagem enviada
-   ![icon\_acknowledged.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_acknowledged.png) - evento de problema reconhecido
-   ![icon\_unacknowledged.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_unacknowledged.png) - evento de problema não reconhecido
-   ![icon\_comment2.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_comment2.png) - um comentário foi adicionado
-   ![icon\_sev\_up1.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_sev_up1.png) - a gravidade do problema foi aumentada (por exemplo, Informação → Aviso)
-   ![icon\_sev\_down1.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_sev_down1.png) - a gravidade do problema foi diminuída (por exemplo, Aviso → Informação)
-   ![icon\_severity\_back.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_severity_back.png) - a gravidade do problema foi alterada, mas retornou ao nível original (por exemplo, Aviso → Informação → Aviso)
-   ![icon\_remote.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_remote.png) - um comando remoto foi executado
-   ![icon\_recovery.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_recovery.png) - o evento de problema foi recuperado
-   ![icon\_closed.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_closed.png) - o problema foi fechado manualmente
-   ![icon\_suppression.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_suppression.png) - o problema foi suprimido
-   ![icon\_unsuppressed.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_unsuppressed.png) - o problema foi dessuprimido
-   ![icon\_symptom.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_symptom.png) - o problema foi convertido em um problema sintoma
-   ![icon\_cause.png](../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/icon_cause.png) - o problema foi convertido em um problema causa

[comment]: # ({/bb42221b-bd839887})
