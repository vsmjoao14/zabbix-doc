[comment]: # ({6eb0119d-6eb0119d})
# 4 Operações de atualização

[comment]: # ({/6eb0119d-6eb0119d})

[comment]: # ({eba5b6e1-68ae5c34})
#### Visão geral

As operações de atualização estão disponíveis em ações com as seguintes fontes de evento:

-   *Triggers* - quando problemas são
    [atualizados](/manual/acknowledgment#updating_problems) por outros usuários,
    ou seja, comentados, reconhecidos, a severidade foi alterada, fechados
    (manualmente);
-   *Serviços* - quando a severidade de um serviço foi alterada, mas o
    serviço ainda não foi recuperado.

Observe que os usuários não recebem notificações sobre suas próprias atualizações.

Tanto mensagens quanto comandos remotos são suportados em operações de atualização.
Embora várias operações possam ser adicionadas, a escalonamento não é suportada - todas
as operações são atribuídas a uma única etapa e, portanto, serão executadas
simultaneamente.

[comment]: # ({/eba5b6e1-68ae5c34})

[comment]: # ({72c9350a-1379ee27})
#### Configurando uma operação de atualização

Para configurar uma operação de atualização, siga estas etapas:

1.  Vá para a guia *Operações* no formulário de [configuração de ação](/manual/config/notifications/action#configuring-an-action).

2.  Para configurar uma nova operação de atualização, clique em *Adicionar* na seção *Operações de atualização*.
Para editar uma operação existente, clique em *Editar* ao lado da operação.

3.  Configure os [detalhes da operação](/manual/config/notifications/action/update_operations#update-operation-details).

![](../../../../../assets/pt/manual/config/notifications/action_operation.png){width="600"}

[comment]: # ({/72c9350a-1379ee27})

[comment]: # ({acb4cc31-175ae116})
#### Detalhes da operação de atualização

![](../../../../../assets/en/manual/config/update_operation_details.png)

As operações de atualização oferecem o mesmo conjunto de parâmetros das [operações de recuperação](/manual/config/notifications/action/recovery_operations#recovery-operation-details).

[comment]: # ({/acb4cc31-175ae116})

