[comment]: # ({29611942-c8e59db6})
# 25 Informações do sistema

[comment]: # ({/29611942-c8e59db6})

[comment]: # ({b25faeae-b25faeae})
#### Visão geral

Este widget exibe as mesmas informações que em *Relatórios* → *[Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix)*, no entanto, um único widget de dashboard pode exibir apenas as estatísticas do sistema ou os nós de alta disponibilidade por vez (não ambos).

[comment]: # ({/b25faeae-b25faeae})

[comment]: # ({6b4b49a5-27793c11})
#### Configuração

Para configurar, selecione *Informações do sistema* como tipo:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/monitoring/system_information.png)

Além dos parâmetros que são [comuns](/manual/web_interface/frontend_sections/dashboards/widgets#common-parameters) 
para todos os widgets, você pode definir as seguintes opções específicas:

|   |   |
|--|--------|
|*Mostrar*|Selecione o que exibir:<br>**Estatísticas do sistema** - exibe um resumo dos principais dados do Zabbix server e do sistema;<br>**Nós de alta disponibilidade** - exibe o status dos nós de alta disponibilidade (se o [cluster de alta disponibilidade](/manual/concepts/server/ha) estiver habilitado).|
|*Mostrar detalhes da verificação de atualização de software*|Marque a caixa de seleção para exibir detalhes da verificação de atualização do software Zabbix.<br>Esta opção só está disponível se a verificação de atualização de software estiver habilitada na [configuração](/manual/appendix/config/zabbix_server#allowsoftwareupdatecheck) do Zabbix server e "Estatísticas do sistema" estiver selecionado no campo *Mostrar*.|

[comment]: # ({/6b4b49a5-27793c11})
