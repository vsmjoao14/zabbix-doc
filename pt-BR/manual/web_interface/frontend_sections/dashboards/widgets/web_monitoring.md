[comment]: # ({bb2998df-54046c3a})
# 30 Monitoramento web

[comment]: # ({/bb2998df-54046c3a})

[comment]: # ({71de2ee3-060ef5ad})
#### Visão geral

Este widget exibe um resumo do status dos cenários de monitoramento web ativos. Consulte a seção [Widget de monitoramento web](#web-monitoring-widget) para obter informações detalhadas.

[comment]: # ({/71de2ee3-060ef5ad})

[comment]: # ({02a27d0b-d0a8a9db})
#### Configuração

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/web_monitoring.png){width="600"}

::: noteclassic
Nos casos em que um usuário não tem permissão para acessar certos elementos do widget, o nome desse elemento aparecerá como *Inacessível* durante a configuração do widget.
Isso resulta em *Item inacessível, Host inacessível, Grupo inacessível, Mapa inacessível e Gráfico inacessível* aparecendo no lugar do nome "real" do elemento.
:::

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Grupos de hosts*|Selecione os grupos de hosts para exibir no widget.<br>Como alternativa, selecione um widget compatível como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para grupos de hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Os dados dos hosts desses grupos de hosts serão exibidos no widget; se nenhum grupo de hosts for inserido, todos os grupos de hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Excluir grupos de hosts*|Selecione os grupos de hosts para ocultar do widget.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um grupo, será exibida uma lista suspensa de grupos correspondentes.<br>Especificar um grupo de hosts pai seleciona implicitamente todos os grupos de hosts aninhados.<br>Os dados dos hosts desses grupos de hosts não serão exibidos no widget. Por exemplo, os hosts 001, 002, 003 podem estar no Grupo A e os hosts 002, 003 também no Grupo B. Se selecionarmos *mostrar* o Grupo A e *excluir* o Grupo B ao mesmo tempo, apenas os dados do host 001 serão exibidos no dashboard.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Hosts*|Selecione os hosts para exibir no widget.<br>Como alternativa, selecione um widget compatível ou o dashboard como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets/#dynamic-parameters) para hosts.<br>Este campo é de preenchimento automático, portanto, ao começar a digitar o nome de um host, será exibida uma lista suspensa de hosts correspondentes.<br>Se nenhum host for inserido, todos os hosts serão exibidos.<br>Este parâmetro não está disponível ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|
|*Tags de cenário*|Especifique tags para limitar o número de cenários web exibidos no widget.<br>É possível incluir ou excluir tags e valores de tags específicos. Várias condições podem ser definidas. A correspondência do nome da tag diferencia maiúsculas de minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tags especificados;<br>**Igual** - inclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Contém** - inclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas);<br>**Não existe** - exclui os nomes de tags especificados;<br>**Não é igual** - exclui os nomes e valores de tags especificados (diferencia maiúsculas de minúsculas);<br>**Não contém** - exclui os nomes de tags especificados onde os valores das tags contêm a string inserida (correspondência de substring, não diferencia maiúsculas de minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição *Ou*;<br>**Ou** - basta que uma condição seja atendida.|
|*Exibir hosts em manutenção*|Inclui hosts que estão em manutenção nas estatísticas.<br>Este parâmetro é rotulado como *Exibir dados em manutenção* ao configurar o widget em um [dashboard de template](/manual/config/templates/template#adding-dashboards).|

[comment]: # ({/02a27d0b-d0a8a9db})

[comment]: # ({8a6ae393-1ca6cedc})
#### Widget de monitoramento web

Depois de concluir a configuração, talvez você queira ver o widget com os dados que ele exibe.
Para isso, vá em *Dashboards*, clique no nome do dashboard onde você criou o widget.

Neste exemplo, você pode ver o widget chamado "Zabbix frontend" exibindo o status do monitoramento web para três grupos de hosts:
"Internal network", "Linux servers" e "Web servers".

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/web_monitoring_2.png)

Um widget de monitoramento web exibe as seguintes informações:

- um nome do widget; abaixo dele, há quatro colunas:
  -  *Host group* - exibe uma lista de grupos de hosts que contêm hosts com cenários web configurados;
  -  *Ok* - exibe o número de cenários web (em verde) quando duas condições são observadas:
     - O Zabbix coletou os dados mais recentes para um ou mais cenários web;
     - todos os passos que foram configurados em um [cenário web](/manual/web_monitoring/example#scenario) estão em "Ok" *[Status](/manual/web_monitoring/example#check-the-results)*.
  -  *Failed* - exibe o número de cenários web (em vermelho), que possuem alguns passos com falha:
     - clique no nome do host, e será aberta uma nova janela; a coluna *Status* fornece informações detalhadas (em vermelho) sobre o passo
       em que o Zabbix falhou ao coletar os dados; e também,
     - dá uma dica para o parâmetro que deve ser corrigido no [formulário de configuração](/manual/web_monitoring/example#scenario).

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/web_monitoring_3.png){width="600"}

  -  *Unknown* - exibe o número de cenários web (em cinza) para os quais o Zabbix não coletou dados,
     nem possui informações sobre os passos com falha.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/web_monitoring_4.png){width="600"}

[comment]: # ({/8a6ae393-1ca6cedc})

[comment]: # ({250cdd98-b138a011})
##### Visualizando o status e os dados

Links clicáveis no widget permitem navegar facilmente e adquirir rapidamente informações completas sobre cada cenário web.
Assim, para visualizar:

- o [Status](/manual/web_monitoring/example#check-the-results) de um cenário web, clique no nome de um grupo de hosts.
- estatísticas mais detalhadas, clique no nome do cenário. Neste exemplo é "Zabbix frontend".
- os detalhes no caso de status *Falhou*, clique no nome de um grupo de hosts; na janela que abrir,
  clique no nome de um cenário web na coluna *Nome*; isso abrirá informações mais detalhadas sobre as etapas configuradas para as quais o Zabbix não conseguiu coletar os dados.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/web_monitoring_5.png){width="600"}

Agora, você pode retornar ao [formulário de configuração do cenário web](/manual/web_monitoring/example#scenario) e corrigir suas configurações.

Para visualizar os detalhes no caso de status *Desconhecido*, você pode repetir os mesmos passos explicados para *Falhou*.

::: noteimportant
Na primeira instância de monitoramento, um cenário web é sempre exibido no estado *Desconhecido*,
que é alterado para o estado *Falhou* ou *Ok* logo após a primeira verificação.
No caso de um host ser monitorado pelo proxy,
a alteração de status ocorre de acordo com a frequência de coleta de dados configurada no proxy.
:::

[comment]: # ({/250cdd98-b138a011})
