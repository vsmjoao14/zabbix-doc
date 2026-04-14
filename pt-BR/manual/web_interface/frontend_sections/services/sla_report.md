[comment]: # ({be8f3d19-315566e5})
# 3 Relatório de SLA

[comment]: # ({/be8f3d19-315566e5})

[comment]: # ({7ce29e83-3b69a682})
### Visão geral

Esta seção permite visualizar relatórios de [SLA](/manual/it_services/sla), com base nos critérios selecionados 
no filtro.

Os relatórios de SLA também podem ser exibidos como um [widget de dashboard](/manual/web_interface/frontend_sections/dashboards/widgets/sla_report).

[comment]: # ({/7ce29e83-3b69a682})

[comment]: # ({18f6e4c9-18f6e4c9})
### Relatório

O filtro permite selecionar o relatório com base no nome do SLA, bem como no 
Nome do Serviço. Também é possível limitar o período exibido.

![](../../../../../assets/en/manual/web_interface/sla_report.png){width="600"}

Cada coluna (período) exibe o SLI para esse período. SLIs que estão em violação do conjunto 
SLO são destacados em vermelho.

20 períodos são exibidos no relatório. Um máximo de 100 períodos podem ser exibidos, se 
tanto as opções de data *De* e *Até* forem especificadas.

[comment]: # ({/18f6e4c9-18f6e4c9})

[comment]: # ({de517979-03eed45c})
### Detalhes do relatório

Se você clicar no nome do serviço no relatório, poderá acessar outro relatório
que exibe uma visão mais detalhada.

![](../../../../../assets/en/manual/web_interface/sla_report_details.png){width="600"}

Observe que a [duração negativa do problema](/manual/web_interface/frontend_sections/monitoring/problems#negative-problem-duration) não afeta o cálculo ou o relatório de SLA.

[comment]: # ({/de517979-03eed45c})
