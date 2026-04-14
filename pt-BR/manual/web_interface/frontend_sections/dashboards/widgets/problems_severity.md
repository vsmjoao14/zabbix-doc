[comment]: # ({464e8b37-4b675dc4})
# 23 Problemas por gravidade

[comment]: # ({/464e8b37-4b675dc4})

[comment]: # ({fd83b094-5f30193d})
#### Visão geral

Neste widget, você pode exibir a contagem de problemas por gravidade. Você pode limitar quais hosts e triggers são exibidos no widget e definir como a contagem de problemas é exibida.

A contagem de problemas é exibida apenas para problemas de causa.

[comment]: # ({/fd83b094-5f30193d})

[comment]: # ({35238a50-20ab3b4d})
#### Configuração

Para configurar, selecione *Problemas por severidade* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/problems_by_severity.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione grupos de hosts para exibir no widget.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é auto-completável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Os dados dos hosts desses grupos de hosts serão exibidos no widget; se nenhum grupo de hosts for inserido, todos os grupos de hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Excluir grupos de hosts*|Selecione grupos de hosts para ocultar do widget.<br>Este campo é auto-completável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Os dados dos hosts desses grupos de hosts não serão exibidos no widget. Por exemplo, os hosts 001, 002, 003 podem estar no Grupo A e os hosts 002, 003 também no Grupo B. Se selecionarmos *exibir* o Grupo A e *excluir* o Grupo B ao mesmo tempo, apenas os dados do host 001 serão exibidos no dashboard.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione hosts para exibir no widget.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é auto-completável, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for inserido, todos os hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Problema*|Você pode limitar o número de hosts com problemas exibidos pelo nome do problema.<br>Se você inserir uma string aqui, apenas aqueles hosts com problemas cujo nome contenha a string inserida serão exibidos.<br>Macros não são expandidas.|
|*Severidade*|Marque as severidades dos problemas para filtrar os problemas a serem exibidos no widget.<br>Se nenhuma severidade for marcada, todos os problemas serão exibidos.|
|*Tags do problema*|Especifique tags de problemas para limitar o número de problemas exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag é sempre sensível a maiúsculas e minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (sensível a maiúsculas e minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não sensível a maiúsculas e minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (sensível a maiúsculas e minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não sensível a maiúsculas e minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|
|*Exibir*|Selecione a opção de exibição:<br>**Grupos de hosts** - exibe problemas por grupo de hosts;<br>**Totais** - exibe um total de problemas para todos os grupos de hosts selecionados em blocos coloridos correspondentes à severidade do problema.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards), e apenas um total de problemas será exibido.|
|*Layout*|Selecione a opção de layout:<br>**Horizontal** - blocos coloridos de totais serão exibidos horizontalmente;<br>**Vertical** - blocos coloridos de totais serão exibidos verticalmente.<br>Este parâmetro está disponível se *Exibir* estiver definido como "Totais".|
|*Exibir dados operacionais*|Exibe dados operacionais (veja a descrição de *[Dados operacionais](/manual/web_interface/frontend_sections/monitoring/problems#operational-data-of-problems)* em *Monitoramento* > *Problemas*) como:<br>**Nenhum** - dados operacionais não serão exibidos<br>**Separadamente** - dados operacionais serão exibidos como uma linha separada<br>**Com o nome do problema** - dados operacionais serão exibidos junto com o nome do problema.|
|*Exibir problemas suprimidos*|Marque a caixa de seleção para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.|
|*Ocultar grupos sem problemas*|Marque a opção *Ocultar grupos sem problemas* para ocultar dados de grupos de hosts sem problemas no widget.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Exibição de problemas*|Exibe a contagem de problemas como:<br>**Todos** - a contagem total de problemas será exibida;<br>**Separados** - a contagem de problemas não reconhecidos será exibida separadamente como um número do total de problemas;<br>**Apenas não reconhecidos** - apenas a contagem de problemas não reconhecidos será exibida.|
|*Exibir linha do tempo*|Marque a caixa de seleção para exibir uma linha do tempo visual.|

[comment]: # ({/35238a50-20ab3b4d})
