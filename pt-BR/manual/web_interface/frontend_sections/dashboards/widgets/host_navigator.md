[comment]: # ({38a58fd8-a33f6eaa})
# 14 Navegador de hosts

[comment]: # ({/38a58fd8-a33f6eaa})

[comment]: # ({c6eab87f-b8a851ac})
#### Visão geral

O widget de navegação de host exibe hosts com base em várias opções de filtragem e agrupamento.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_navigator.png)

O widget também permite controlar as informações exibidas em outros widgets com base no host selecionado.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_navigator_control.png){width="600"}

Os grupos pelos quais os hosts são organizados podem ser expandidos ou recolhidos.

Para grupos, problemas e hosts em manutenção, detalhes adicionais são acessíveis por dicas ao passar o mouse.

[comment]: # ({/c6eab87f-b8a851ac})

[comment]: # ({c5b647eb-bdc1631f})
#### Configuração

Para configurar, selecione *Host navigator* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/host_navigator_configuration.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione grupos de hosts.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa de grupos correspondentes.<br>Selecionar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados; se nenhum grupo de hosts for selecionado, o widget exibirá todos os hosts de todos os grupos de hosts.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Padrões de host*|Digite padrões de host ou selecione hosts existentes como padrões de host. Hosts que correspondam aos padrões especificados serão exibidos no host navigator.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um host, será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for selecionado, o widget exibirá todos os hosts.<br><br>Padrões curinga podem ser usados para seleção (por exemplo, `*` retornará hosts que correspondam a zero ou mais caracteres; `Zabbix*` retornará hosts que comecem com "Zabbix").<br>Para especificar um padrão curinga, digite a string manualmente e pressione *Enter*. Ao começar a digitar, uma lista suspensa mostrará hosts correspondentes limitados àqueles pertencentes a hosts dentro dos *Grupos de hosts* selecionados, se houver.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Status do host*|Filtre quais hosts exibir com base em seu status (qualquer, habilitado, desabilitado).<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags do host*|Especifique tags para filtrar os hosts exibidos no widget.<br>É possível incluir e também excluir tags e valores de tags específicos. Várias condições podem ser definidas.<br>A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Severidade*|Marque as severidades de problema para filtrar os hosts com problemas a serem exibidos no widget.<br>Se nenhuma severidade for marcada, todos os hosts com todos os problemas serão exibidos.|
|*Exibir hosts em manutenção*|Marque esta caixa de seleção para exibir hosts em manutenção (neste caso, o ícone de manutenção será exibido ao lado do nome do host).<br><br>Este parâmetro é rotulado como *Exibir dados em manutenção* ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Exibir problemas*|Filtre quais problemas exibir com os hosts no widget com base em seu status (todos, não suprimidos, nenhum).|
|*Agrupar por*|Adicione um atributo de agrupamento pelo qual agrupar os hosts selecionados:<br>**Grupo de hosts** - agrupa hosts por seu grupo de hosts;<br>**Valor da tag** - insira um nome de tag para agrupar hosts pelos valores dessa tag (por exemplo, insira "cidade" para agrupar hosts pelos valores "Riga", "Tóquio", etc.);<br>**Severidade** - agrupa hosts por suas severidades de problema.<br><br>Se *Exibir problemas* estiver configurado para exibir problemas, eles serão exibidos da seguinte forma:<br>- para cada grupo de severidade, apenas a contagem de problemas correspondente é exibida;<br>- para cada host, todas as suas contagens de problemas são exibidas.<br>Observe que os hosts serão agrupados apenas pelas severidades marcadas no parâmetro *Severidade*; se nenhuma severidade for marcada, todos os hosts serão agrupados por todas as severidades.<br><br>Os atributos de agrupamento podem ser reordenados arrastando para cima ou para baixo pela alça antes do nome do grupo. Observe que a ordem dos atributos de agrupamento determina a ordem de aninhamento dos grupos. Por exemplo, especificar vários nomes de tags (1: cor, 2: cidade) resultará em hosts agrupados por cor (vermelho, azul, etc.) e depois por cidade (Riga, Tóquio, etc.).<br><br>Um host pode ser exibido em vários grupos dependendo dos atributos de agrupamento configurados (por exemplo, ao agrupar por grupo de hosts e o host pertencer a vários grupos de hosts). Clicar nesses hosts os seleciona e destaca em todos os grupos.<br>Hosts que não correspondem aos atributos de agrupamento configurados são exibidos no grupo *Sem categoria*.<br><br>Até 10 atributos de agrupamento podem ser especificados, e todos devem ser exclusivos.<br>Se nenhum atributo de agrupamento for especificado, os hosts não serão agrupados.|
|*Limite de hosts*|Digite o número máximo de hosts a serem exibidos. Os valores possíveis variam de 1 a 9999.<br><br>Quando houver mais hosts disponíveis para exibição do que o limite definido, uma mensagem correspondente será exibida abaixo dos hosts exibidos (por exemplo, "100 de 100+ hosts são exibidos").<br>Observe que o limite de hosts configurado também afeta a exibição dos grupos configurados; por exemplo, se o limite de hosts for definido como 100 e os hosts forem agrupados por valores de tags (mais de 200), apenas os primeiros 100 valores de tags com os hosts correspondentes serão exibidos no widget.<br><br>Este parâmetro não é afetado pelo parâmetro *Limite para resultados de pesquisa e filtro* em *Administração* → *Geral* → [*GUI*](/manual/web_interface/frontend_sections/administration/general#gui).<br><br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/c5b647eb-bdc1631f})
