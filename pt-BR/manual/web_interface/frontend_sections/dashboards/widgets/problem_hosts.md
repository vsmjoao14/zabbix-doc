[comment]: # ({dddbf4df-ebb3a9a4})
# 21 Hosts com problemas

[comment]: # ({/dddbf4df-ebb3a9a4})

[comment]: # ({9cb7def0-3853d2c7})
#### Visão geral

No widget de host com problema, você pode exibir a contagem de problemas por grupo de hosts e a maior gravidade de problema dentro de um grupo.

A contagem de problemas é exibida apenas para problemas de causa.

[comment]: # ({/9cb7def0-3853d2c7})

[comment]: # ({4eb1d989-5709a5f0})
#### Configuração

Para configurar, selecione *Hosts com problemas* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/problem_hosts.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione os grupos de hosts a serem exibidos no widget.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é de preenchimento automático, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Os dados dos hosts desses grupos de hosts serão exibidos no widget; se nenhum grupo de hosts for inserido, todos os grupos de hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Excluir grupos de hosts*|Selecione os grupos de hosts a serem ocultados do widget.<br>Este campo é de preenchimento automático, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Os dados dos hosts desses grupos de hosts não serão exibidos no widget. Por exemplo, os hosts 001, 002, 003 podem estar no Grupo A e os hosts 002, 003 também no Grupo B. Se selecionarmos *exibir* o Grupo A e *excluir* o Grupo B ao mesmo tempo, apenas os dados do host 001 serão exibidos no dashboard.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione os hosts a serem exibidos no widget.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é de preenchimento automático, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for inserido, todos os hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Problema*|Você pode limitar o número de hosts com problemas exibidos pelo nome do problema.<br>Se você inserir uma string aqui, apenas aqueles hosts com problemas cujo nome contenha a string inserida serão exibidos.<br>Macros não são expandidas.|
|*Severidade*|Marque as severidades dos problemas para filtrar os problemas a serem exibidos no widget.<br>Se nenhuma severidade for marcada, todos os problemas serão exibidos.|
|*Tags do problema*|Especifique tags de problema para limitar o número de problemas exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|
|*Exibir problemas suprimidos*|Marque a caixa de seleção para exibir problemas que, de outra forma, seriam suprimidos (não exibidos) devido à manutenção do host.|
|*Ocultar grupos sem problemas*|Marque a opção *Ocultar grupos sem problemas* para ocultar dados de grupos de hosts sem problemas no widget.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Exibição do problema*|Exibir a contagem de problemas como:<br>**Todos** - a contagem total de problemas será exibida;<br>**Separados** - a contagem de problemas não reconhecidos será exibida separadamente como um número da contagem total de problemas;<br>**Apenas não reconhecidos** - apenas a contagem de problemas não reconhecidos será exibida.|

[comment]: # ({/4eb1d989-5709a5f0})
