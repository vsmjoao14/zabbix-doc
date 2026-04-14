[comment]: # ({8cd9b935-f9e8f670})
# 2 SLA

[comment]: # ({/8cd9b935-f9e8f670})

[comment]: # ({6ec21f79-b5ff62ed})
### Visão geral

Depois que os [serviços](/manual/it_services/service_tree) são criados, você pode começar a monitorar se seu desempenho está de acordo com o acordo de nível de serviço (SLA).

A seção de menu *Serviços->SLA* permite configurar SLAs para vários serviços. Um SLA no Zabbix define o objetivo de nível de serviço (SLO), a programação de tempo de atividade esperada e os períodos de inatividade planejados.

SLAs e serviços são correspondidos por [tags de serviço](/manual/it_services/service_tree#tags). O mesmo SLA pode ser aplicado a vários serviços - o desempenho será medido separadamente para cada serviço correspondente. Um único serviço pode ter vários SLAs atribuídos - os dados de cada um dos SLAs serão exibidos separadamente.

Nos relatórios de SLA, o Zabbix fornece dados do Indicador de Nível de Serviço (SLI), que mede a disponibilidade real do serviço. Se um serviço atende às metas do SLA é determinado comparando o SLO (disponibilidade esperada em %) com o SLI (disponibilidade real em %).

[comment]: # ({/6ec21f79-b5ff62ed})

[comment]: # ({1dfbcc82-d99c84a0})
### Configuração

Para criar um novo SLA, clique no botão *Criar SLA*.

A aba **SLA** permite especificar os parâmetros gerais do SLA.

![](../../../assets/en/manual/web_interface/sla.png){width=600}

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Insira o nome do SLA. |
|*SLO*|Insira o objetivo do nível de serviço (SLO) como porcentagem. |
|*Período de relatório*|Selecione o período de relatório do SLI usado para calcular os dados do SLI no [Relatório de SLA](/manual/web_interface/frontend_sections/services/sla_report):<br>**Diário** - cada dia, das 00:00:00 às 23:59:59.<br>**Semanal** - cada semana, do domingo 00:00:00 ao sábado 23:59:59.<br>**Mensal** - cada mês, do primeiro dia 00:00:00 ao último dia 23:59:59.<br>**Trimestral** - cada trimestre do calendário: Q1 (jan–mar), Q2 (abr–jun), Q3 (jul–set), Q4 (out–dez).<br>**Anual** - cada ano do calendário, de 1º de janeiro 00:00:00 a 31 de dezembro 23:59:59.|
|*Fuso horário*|Selecione o fuso horário do SLA. |
|*Agenda*|Selecione a agenda do SLA - 24x7 ou personalizada. |
|*Data efetiva*|Selecione a data de início do cálculo do SLA. |
|*Tags de serviço*|Adicione tags de serviço para identificar os serviços aos quais este SLA deve ser aplicado. <br> **Nome** - nome da tag de serviço, deve ser uma correspondência exata, sensível a maiúsculas e minúsculas. <br> **Operação** - selecione *Igual* se o valor da tag deve corresponder exatamente (sensível a maiúsculas e minúsculas) ou *Contém* se parte do valor da tag deve corresponder (não sensível a maiúsculas e minúsculas). <br> **Valor** - valor da tag de serviço a ser pesquisado de acordo com a operação selecionada.<br> O SLA é aplicado a um serviço, se pelo menos uma tag de serviço corresponder.  |
|*Descrição*|Adicione uma descrição para o SLA. |
|*Habilitado*|Marque a caixa de seleção para habilitar o cálculo do SLA. |

A aba **Períodos de indisponibilidade excluídos** permite especificar períodos de indisponibilidade
que são excluídos do cálculo do SLA.

![](../../../assets/en/manual/web_interface/sla_b.png){width=600}

Clique em *Adicionar* para configurar períodos de indisponibilidade excluídos, depois insira o nome do período, a data de início e a duração.

[comment]: # ({/1dfbcc82-d99c84a0})

[comment]: # ({90896fd3-fb78ef0c})
### Relatórios de SLA

Como um serviço se comporta em relação a um SLA é visível no [relatório de SLA](/manual/web_interface/frontend_sections/services/sla_report). Os relatórios de SLA podem ser visualizados:

  - na seção *SLA* clicando no hiperlink do relatório de SLA;
  - na seção *Serviços* clicando no nome do SLA na guia de informações;
  - no [widget](/manual/web_interface/frontend_sections/dashboards/widgets/sla_report) do Dashboard *Relatório de SLA*.
  
  Uma vez que um SLA esteja configurado, a guia *Info* na seção de serviços também exibirá algumas informações sobre o desempenho do serviço.

[comment]: # ({/90896fd3-fb78ef0c})

