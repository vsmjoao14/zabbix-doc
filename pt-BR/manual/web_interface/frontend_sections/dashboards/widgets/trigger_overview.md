[comment]: # ({a9038244-da50605d})
# 28 Visão geral do trigger

[comment]: # ({/a9038244-da50605d})

[comment]: # ({6450b9c4-8f45cbdc})
#### Visão geral

No widget de visão geral de triggers, você pode exibir os estados das triggers para um grupo de hosts.

-   Os estados das triggers são exibidos como blocos coloridos
    (a cor dos blocos para triggers de PROBLEMA depende da cor de severidade do problema, que pode ser ajustada na tela de [atualização de problema](/manual/acknowledgment#updating_problems)).
    Observe que alterações recentes no estado da trigger (nos últimos 2 minutos) serão exibidas como blocos piscando.
-   Setas cinzas para cima e para baixo indicam triggers que possuem dependências. Ao passar o mouse, os detalhes das dependências são revelados.
-   Um ícone de caixa de seleção indica problemas reconhecidos.
    Todos os problemas ou problemas resolvidos da trigger devem ser reconhecidos para que este ícone seja exibido.

Clicar em um bloco de trigger fornece links dependentes do contexto para eventos de problema da trigger, tela de reconhecimento de problema, configuração da trigger, URL da trigger ou um gráfico simples/lista de valores mais recentes.

Observe que 50 registros são exibidos por padrão (configurável em
*Administração* → *Geral* →
*[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*,
usando a opção *Número máximo de colunas e linhas nas tabelas de visão geral*).
Se existirem mais registros do que o configurado para exibição, uma mensagem será exibida na parte inferior da tabela, solicitando critérios de filtragem mais específicos. Não há paginação. Observe que esse limite é aplicado primeiro, antes de qualquer filtragem adicional dos dados, por exemplo, por tags.

[comment]: # ({/6450b9c4-8f45cbdc})

[comment]: # ({d4df9a33-d9e485e9})
#### Configuração

Para configurar, selecione *Visão geral de triggers* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/trigger_overview.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Mostrar*|Filtrar triggers pelo estado do trigger:<br>**Problemas recentes** - *(padrão)* mostra triggers que recentemente estiveram ou ainda estão em estado de PROBLEMA (resolvidos e não resolvidos);<br>**Problemas** - mostra triggers que estão em estado de PROBLEMA (não resolvidos);<br>**Qualquer** - mostra todos os triggers.|
|*Grupos de hosts*|Selecione grupos de hosts.<br>Alternativamente, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é autocompletável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione hosts.<br>Alternativamente, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é autocompletável, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags de problema*|Especifique tags para filtrar os triggers exibidos no widget.<br>É possível incluir e também excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>**Nota:** Se o parâmetro *Mostrar* estiver definido como 'Qualquer', todos os triggers serão exibidos mesmo que as tags sejam especificadas. No entanto, enquanto as alterações recentes de estado do trigger (exibidas como blocos piscando) serão atualizadas para todos os triggers, os detalhes do estado do trigger (cor de severidade do problema e se o problema foi reconhecido) serão atualizados apenas para triggers que correspondam às tags especificadas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|
|*Mostrar problemas suprimidos*|Marque a caixa de seleção para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.|
|*Localização dos hosts*|Selecione a localização do host - esquerda ou topo.<br>Este parâmetro é rotulado como *Localização do host* ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/d4df9a33-d9e485e9})
