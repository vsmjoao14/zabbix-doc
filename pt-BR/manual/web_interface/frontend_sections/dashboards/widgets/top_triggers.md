[comment]: # ({1318e038-heading})
# 27 Principais triggers

[comment]: # ({/1318e038-heading})

[comment]: # ({f6c2ba3d-overview})
#### Visão geral

No widget *Top triggers*, você pode ver os triggers com o maior número de problemas.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers.png){width="600"}

O número máximo de triggers que podem ser exibidos é 1000 (100 antes do Zabbix 7.0.6). Ao visualizar o widget em um dashboard, é possível selecionar
o período de tempo para exibir os dados.

As informações sobre os top triggers também estão disponíveis na seção de menu *Relatórios* → [*Top 100 triggers*](/manual/web_interface/frontend_sections/reports/triggers_top).

[comment]: # ({/f6c2ba3d-overview})

[comment]: # ({97ba8280-config})
#### Configuração

Para configurar, selecione *Top triggers* como tipo de widget:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/dashboards/widgets/top_triggers_configuration.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione os grupos de hosts para exibir problemas no widget.<br>Este campo é auto-completável, então ao começar a digitar o nome de um grupo será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Problemas desses grupos de hosts serão exibidos no widget; se nenhum grupo de hosts for inserido, problemas de todos os grupos de hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione os hosts para exibir problemas no widget.<br>Este campo é auto-completável, então ao começar a digitar o nome de um host será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for inserido, problemas de todos os hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Problema*|Você pode visualizar os triggers para problemas específicos apenas. Para isso, insira a string a ser correspondida no nome do problema.<br>Macros não são expandidas.|
|*Severidade*|Marque as severidades dos triggers para filtrar os triggers a serem exibidos no widget.<br>Se nenhuma severidade for marcada, todos os triggers serão exibidos.|
|*Tags do problema*|Especifique as tags dos problemas a serem exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Existem vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Diferente** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|
|*Período de tempo*|Selecione a [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para o período de tempo:<br>**Dashboard** - define o seletor *Período de tempo* como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível (*Gráfico*, *Gráfico (clássico)*, *Protótipo de gráfico*) como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>A [sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>A [sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Limite de triggers*|Defina o número de triggers a serem exibidos. Faixa de valores possível: 1-1000 (1-100 antes do Zabbix 7.0.6).|

[comment]: # ({/97ba8280-config})
