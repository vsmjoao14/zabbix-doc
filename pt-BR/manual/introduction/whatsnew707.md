[comment]: # ({d06988c6-92acb257})
# 12 Novidades do Zabbix 7.0.7

[comment]: # ({/d06988c6-92acb257})

[comment]: # ({17a278b9-59850d67})
#### Filtrar o uso do tipo de mídia em ações

A opção *Exibir ações* foi adicionada ao filtro de [tipos de mídia](/manual/web_interface/frontend_sections/alerts/mediatypes#using-filter).
Agora você pode usar o filtro para exibir ações na coluna *Usado em ações* com base no escopo de uso do tipo de mídia (definido pelo parâmetro *Enviar para o tipo de mídia* nos [detalhes da operação](/manual/config/notifications/action/operation#operation-details) da ação).

Além disso, o parâmetro *Enviar apenas para* nos [detalhes da operação](/manual/config/notifications/action/operation#operation-details) da ação foi renomeado para *Enviar para o tipo de mídia*, e sua opção *Todos* foi renomeada para *Todos disponíveis*.

[comment]: # ({/17a278b9-59850d67})

[comment]: # ({f37041e3-a95941f3})
#### Transmissão automática da primeira entidade nos widgets

Os widgets que suportam a seleção de entidades (por exemplo, *Navegador de item*) agora transmitem automaticamente os dados da primeira entidade disponível, sem a necessidade de selecionar a entidade primeiro.
Para mais detalhes, consulte [Comportamento do widget](/manual/web_interface/frontend_sections/dashboards/widgets#widget-behavior).

[comment]: # ({/f37041e3-a95941f3})

[comment]: # ({ebf7716c-8de21223})
#### Identificando items com a maior fila de tarefas de pré-processamento

Uma propriedade top.peak foi adicionada à saída do [diaginfo](/manual/concepts/server#runtime-control), permitindo identificar os items com a maior fila de tarefas de pré-processamento.

[comment]: # ({/ebf7716c-8de21223})

[comment]: # ({ac545e4e-f5456fb9})
#### Templates

Todos os templates foram atualizados para reintroduzir os prefixos de nome de trigger que foram removidos no Zabbix 7.0.0.

Para outras alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.7).

[comment]: # ({/ac545e4e-f5456fb9})
