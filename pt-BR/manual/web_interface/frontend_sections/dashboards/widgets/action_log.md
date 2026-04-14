[comment]: # ({38b63d3a-38b63d3a})
# 1 Log de ações

[comment]: # ({/38b63d3a-38b63d3a})

[comment]: # ({52abdbb1-b37edab5})
#### Visão geral

No widget de log de ação, você pode exibir detalhes das operações de ação (notificações, comandos remotos).
Ele replica informações de *Relatórios → [Log de ação](/manual/web_interface/frontend_sections/reports/action_log)*.

Até 1000 registros podem ser exibidos (100 antes do Zabbix 7.0.6).

[comment]: # ({/52abdbb1-b37edab5})

[comment]: # ({ef41ccf8-95422d28})
#### Configuração

Para configurar, selecione *Action log* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/action_log.png){width="600"}

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Destinatários*|Filtra as entradas por destinatários. Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um destinatário, será exibida uma lista suspensa de destinatários correspondentes. Se nenhum destinatário for selecionado, os detalhes das operações de ação para todos os destinatários serão exibidos.|
|*Ações*|Filtra as entradas por ações. Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de uma ação, será exibida uma lista suspensa de ações correspondentes. Se nenhuma ação for selecionada, os detalhes das operações de ação para todas as ações serão exibidos.|
|*Tipos de mídia*|Filtra as entradas por tipos de mídia. Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um tipo de mídia, será exibida uma lista suspensa de tipos de mídia correspondentes. Se nenhum tipo de mídia for selecionado, os detalhes das operações de ação para todos os tipos de mídia serão exibidos.|
|*Status*|Marque a caixa de seleção para filtrar as entradas pelo respectivo status:<br>**Em andamento** - são exibidas as operações de ação que estão em andamento;<br>**Enviado/Executado** - são exibidas as operações de ação que enviaram uma notificação ou foram executadas;<br>**Falhou** - são exibidas as operações de ação que falharam.|
|*String de pesquisa*|Filtra as entradas pelo conteúdo da mensagem/comando remoto. Se você inserir uma string aqui, somente as operações de ação cuja mensagem/comando remoto contenha a string inserida serão exibidas. Macros não são resolvidas.|
|*Período de tempo*|Filtra as entradas por período de tempo. Selecione a [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para o período de tempo:<br>**Dashboard** - define o seletor *Período de tempo* como fonte de dados;<br>**Widget** - define um widget compatível especificado no parâmetro *Widget* como fonte de dados;<br>**Personalizado** - define o período de tempo especificado nos parâmetros *De* e *Até* como fonte de dados; se definido, um ícone de relógio será exibido no canto superior direito do widget, indicando o tempo definido ao passar o mouse.|
|*Widget*|Digite ou selecione um widget compatível como fonte de dados para o período de tempo.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Widget".|
|*De*|Digite ou selecione o início do período de tempo.<br>A [sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Até*|Digite ou selecione o final do período de tempo.<br>A [sintaxe de tempo relativo](/manual/web_interface/time_period_selector) (`now`, `now/d`, `now/w-1w`, etc.) é suportada.<br>Este parâmetro está disponível se *Período de tempo* estiver definido como "Personalizado".|
|*Ordenar entradas por*|Ordena as entradas por:<br>**Hora** (decrescente ou crescente);<br>**Tipo** (decrescente ou crescente);<br>**Status** (decrescente ou crescente);<br>**Destinatário** (decrescente ou crescente).|
|*Exibir linhas*|Define quantas linhas do log de ações serão exibidas no widget.|

[comment]: # ({/ef41ccf8-95422d28})
