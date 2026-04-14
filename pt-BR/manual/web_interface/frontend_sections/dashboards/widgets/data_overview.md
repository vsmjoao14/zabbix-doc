[comment]: # ({093ad1f3-093ad1f3})
# 3 Visão geral dos dados

[comment]: # ({/093ad1f3-093ad1f3})

[comment]: # ({1e2c7af2-3c27cf5e})
::: noteimportant
Este widget está obsoleto e será removido na próxima versão principal.
Considere usar o widget [*Top hosts*](/manual/web_interface/frontend_sections/dashboards/widgets/top_hosts) em seu lugar.
:::

[comment]: # ({/1e2c7af2-3c27cf5e})

[comment]: # ({2191964a-fb44b8b3})
#### Visão geral

No widget de visão geral dos dados, você pode exibir os dados mais recentes para um grupo de hosts.

A cor dos itens de problema é baseada na cor de severidade do problema, que pode ser ajustada na tela de [atualização de problema](/manual/acknowledgment#updating_problems).

Por padrão, apenas os valores que se enquadram nas últimas 24 horas são exibidos. Esse limite foi introduzido com o objetivo de melhorar o tempo de carregamento inicial para páginas grandes de dados mais recentes. Esse limite é configurável em *Administração* → *Geral* → *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*, usando a opção *Período máximo de exibição do histórico*.

Clicar em um dado oferece links para alguns gráficos predefinidos ou valores mais recentes.

Observe que 50 registros são exibidos por padrão (configurável em *Administração* → *Geral* → *[GUI](/manual/web_interface/frontend_sections/administration/general#gui)*, usando a opção *Número máximo de colunas e linhas nas tabelas de visão geral*). Se existirem mais registros do que o configurado para exibir, uma mensagem será exibida na parte inferior da tabela, solicitando critérios de filtragem mais específicos. Não há paginação. Observe que esse limite é aplicado primeiro, antes de qualquer filtragem adicional dos dados, por exemplo, por tags.

[comment]: # ({/2191964a-fb44b8b3})

[comment]: # ({bca870dd-f4866132})
#### Configuração

Para configurar, selecione *Visão geral dos dados* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/data_overview.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione grupos de hosts.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa de grupos correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione hosts.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um host, será exibida uma lista suspensa de hosts correspondentes.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags de item*|Especifique tags para limitar a quantidade de dados de item exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|
|*Mostrar problemas suprimidos*|Marque a caixa de seleção para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.|
|*Localização dos hosts*|Selecione a localização dos hosts - esquerda ou topo.<br>Este parâmetro é rotulado como *Localização do host* ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/bca870dd-f4866132})
