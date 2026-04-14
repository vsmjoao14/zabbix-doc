[comment]: # ({41272003-791a9202})
# 22 Problemas

[comment]: # ({/41272003-791a9202})

[comment]: # ({6510ba52-a5eba2b2})
#### Visão geral

Neste widget, você pode exibir problemas atuais.
As informações neste widget são semelhantes a *Monitoramento* > *Problemas*.

Até 1000 registros podem ser exibidos (100 antes do Zabbix 7.0.6).

[comment]: # ({/6510ba52-a5eba2b2})

[comment]: # ({a2029924-e51a32f4})
#### Configuração

Para configurar, selecione *Problemas* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/problems_widget.png){width="600"}

Você pode limitar quantos problemas são exibidos no widget de várias maneiras - por status do problema, nome do problema, severidade, grupo de hosts, host, tag de evento, status de reconhecimento, etc.

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Mostrar*|Filtrar por status do problema:<br>**Problemas recentes** - problemas não resolvidos e recentemente resolvidos são exibidos (padrão);<br>**Problemas** - apenas problemas não resolvidos são exibidos;<br>**Histórico** - o histórico de todos os eventos é exibido.|
|*Grupos de hosts*|Selecione grupos de hosts para exibir problemas no widget.<br>Alternativamente, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é auto-completável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Problemas desses grupos de hosts serão exibidos no widget; se nenhum grupo de hosts for inserido, problemas de todos os grupos de hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Excluir grupos de hosts*|Selecione grupos de hosts para ocultar problemas do widget.<br>Este campo é auto-completável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Problemas desses grupos de hosts não serão exibidos no widget. Por exemplo, os hosts 001, 002, 003 podem estar no Grupo A e os hosts 002, 003 também no Grupo B. Se selecionarmos para *mostrar* o Grupo A e *excluir* o Grupo B ao mesmo tempo, apenas problemas do host 001 serão exibidos no widget.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione hosts para exibir problemas no widget.<br>Alternativamente, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é auto-completável, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for inserido, problemas de todos os hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Problema*|Você pode limitar o número de problemas exibidos pelo nome.<br>Se você inserir uma string aqui, apenas os problemas cujo nome contenha a string inserida serão exibidos.<br>Macros não são expandidas.|
|*Severidade*|Marque as severidades dos problemas para filtrar os problemas a serem exibidos no widget.<br>Se nenhuma severidade for marcada, todos os problemas serão exibidos.|
|*Tags do problema*|Especifique tags de problemas para limitar o número de problemas exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.<br><br>Ao filtrar, as tags especificadas aqui serão exibidas primeiro com o problema, a menos que sejam substituídas pela lista *Prioridade de exibição da tag* (veja abaixo).|
|*Mostrar tags*|Selecione o número de tags exibidas:<br>**Nenhuma** - nenhuma coluna *Tags*;<br>**1** - a coluna *Tags* contém uma tag;<br>**2** - a coluna *Tags* contém duas tags;<br>**3** - a coluna *Tags* contém três tags.<br>Para ver todas as tags do problema, passe o mouse sobre o ícone de três pontos.|
|*Nome da tag*|Selecione o modo de exibição do nome da tag:<br>**Completo** - nomes e valores das tags são exibidos por completo;<br>**Abreviado** - nomes das tags são abreviados para 3 símbolos, mas os valores das tags são exibidos por completo;<br>**Nenhum** - apenas os valores das tags são exibidos; sem nomes.|
|*Prioridade de exibição da tag*|Insira a prioridade de exibição da tag para um problema, como uma lista de tags separadas por vírgula.<br>Devem ser usados apenas nomes de tags, sem valores.<br>Exemplo: `Services,Applications,Application`<br>As tags desta lista sempre serão exibidas primeiro, substituindo a ordenação natural por ordem alfabética.|
|*Mostrar dados operacionais*|Selecione o modo de exibição dos [dados operacionais](/manual/web_interface/frontend_sections/monitoring/problems#operational_data_of_problems):<br>**Nenhum** - nenhum dado operacional é exibido;<br>**Separadamente** - os dados operacionais são exibidos em uma coluna separada;<br>**Com o nome do problema** - adiciona os dados operacionais ao nome do problema, usando parênteses para os dados operacionais.|
|*Mostrar sintomas*|Marque a caixa de seleção para exibir em sua própria linha problemas classificados como sintomas.|
|*Mostrar problemas suprimidos*|Marque a caixa de seleção para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host ou à [supressão de problema](/manual/acknowledgment/suppression) individual.|
|*Status de reconhecimento*|Filtre para exibir todos os problemas, apenas problemas não reconhecidos ou apenas problemas reconhecidos. Marque a caixa de seleção adicional para filtrar aqueles problemas já reconhecidos por você.|
|*Ordenar entradas por*|Ordenar entradas por:<br>**Hora** (decrescente ou crescente);<br>**Severidade** (decrescente ou crescente);<br>**Nome do problema** (decrescente ou crescente);<br>**Host** (decrescente ou crescente).<br><br>Ordenar entradas por **Host** (decrescente ou crescente) não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Mostrar linha do tempo*|Marque a caixa de seleção para exibir uma linha do tempo visual.|
|*Destacar linha inteira*|Marque a caixa de seleção para destacar a linha completa para problemas não resolvidos. A cor da severidade do problema é usada para destacar.<br>*Destacar linha inteira* não está disponível nos temas de alto contraste.<br>Esta opção é suportada desde o Zabbix 7.0.19.|
|*Mostrar linhas*|Especifique o número de linhas de problemas a serem exibidas.|

[comment]: # ({/a2029924-e51a32f4})

[comment]: # ({c3ab299c-699e3996})
#### Usando o widget

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/problems_widget_view.png){width="600"}

O widget de problemas oferece acesso rápido a informações adicionais:

- Clique na data do problema (na coluna Hora) ou na data de recuperação (na coluna Hora de recuperação) para visualizar os [detalhes do evento](/manual/web_interface/frontend_sections/monitoring/problems#viewing-details).
- Se o campo Info não estiver vazio, passe o mouse sobre o ícone exibido para ver detalhes adicionais.
- Clique no nome do host para abrir o [menu do host](/manual/web_interface/menu/host_menu).
- Clique no nome do problema para abrir o [menu de evento](/manual/web_interface/menu/event_menu).
- Passe o mouse ou clique sobre a duração do problema para visualizar o [popup de evento de problema](#problem-event-popup).
- Pressionar Atualizar abre uma janela de [Atualizar problema](/manual/acknowledgment#updating-problems).
- Passe o mouse ou pressione o ícone de seta cinza na coluna Ações para ver a lista de ações executadas.

##### Popup de evento de problema

O popup de evento de problema inclui a lista de eventos de problema para este trigger e, se definido, a descrição do trigger e uma URL clicável.

![](../../../../../../assets/en/manual/web_interface/problem_event_popup.png){width="600"}

Para exibir o popup de evento de problema:

-   Passe o mouse sobre a duração do problema na coluna *Duração* do widget *Problemas*.
O popup desaparece assim que você remove o mouse da duração.
-   Clique na duração na coluna *Duração* do widget *Problemas*.
O popup desaparece somente se você clicar novamente na duração.

[comment]: # ({/c3ab299c-699e3996})
