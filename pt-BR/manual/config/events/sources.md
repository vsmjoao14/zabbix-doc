[comment]: # ({e9a8ab7a-e9a8ab7a})
# 2 Outras fontes de eventos

[comment]: # ({/e9a8ab7a-e9a8ab7a})

[comment]: # ({071dda8a-071dda8a})
#### Eventos de serviço

Eventos de serviço são gerados apenas se as ações de serviço para esses eventos estiverem habilitadas. Nesse caso, cada alteração de status do serviço cria um novo evento:

-   Evento de problema - quando o status do serviço é alterado de OK para PROBLEMA
-   Evento de OK - quando o status do serviço é alterado de PROBLEMA para OK

O evento contém detalhes da alteração do estado do serviço - quando ocorreu e qual é o novo estado.

[comment]: # ({/071dda8a-071dda8a})

[comment]: # ({56fdf620-3ae80f24})
#### Eventos de descoberta

O Zabbix verifica periodicamente os intervalos de IP definidos nas regras de descoberta de rede.
A frequência da verificação é configurável para cada regra individualmente. Uma vez que um host ou serviço é descoberto, um evento de descoberta (ou vários eventos) é gerado.

O Zabbix gera os seguintes eventos:

|Evento|Quando é gerado|
|--|--------|
|Serviço Ativo|Toda vez que o Zabbix detecta um serviço ativo.|
|Serviço Inativo|Toda vez que o Zabbix não consegue detectar o serviço.|
|Host Ativo|Se pelo menos um dos serviços estiver ATIVO para o IP.|
|Host Inativo|Se todos os serviços não estiverem respondendo.|
|Serviço Descoberto|Se o serviço voltar após uma indisponibilidade ou for descoberto pela primeira vez.|
|Serviço Perdido|Se o serviço for perdido após estar ativo.|
|Host Descoberto|Se o host voltar após uma indisponibilidade ou for descoberto pela primeira vez.|
|Host Perdido|Se o host for perdido após estar ativo.|

[comment]: # ({/56fdf620-3ae80f24})

[comment]: # ({405d2609-5d514e59})
#### Eventos de autorregistro de agent ativo

O autorregistro de agent ativo cria eventos no Zabbix.

Se configurado, um evento de autorregistro de agent ativo é criado quando um agent ativo anteriormente desconhecido solicita verificações ou se os metadados do host foram alterados. O server adiciona um novo host autorregistrado, usando o endereço IP e a porta recebidos do agent.

Para mais informações, consulte a página de [autoregistro de agent ativo](/manual/discovery/auto_registration).

[comment]: # ({/405d2609-5d514e59})

[comment]: # ({345e340c-d156b0a7})
#### Eventos internos

Eventos internos ocorrem quando:

-   um item muda de estado de 'normal' para 'não suportado'
-   um item muda de estado de 'não suportado' para 'normal'
-   uma regra de descoberta de baixo nível muda de estado de 'normal' para 'não suportado'
-   uma regra de descoberta de baixo nível muda de estado de 'não suportado' para 'normal'
-   um trigger muda de estado de 'normal' para 'desconhecido'
-   um trigger muda de estado de 'desconhecido' para 'normal'

O objetivo de introduzir eventos internos é permitir que os usuários sejam notificados quando qualquer evento interno ocorrer, por exemplo, um item se tornar não suportado e parar de coletar dados.

Eventos internos só são criados quando ações internas para esses eventos estão habilitadas. Para interromper a geração de eventos internos (por exemplo, para itens que se tornam não suportados), desabilite todas as ações para eventos internos em Alertas → Ações → Ações internas.

::: noteclassic
 Se as ações internas estiverem desabilitadas, enquanto um objeto estiver no estado 'não suportado', o evento de recuperação para esse objeto ainda será criado.

Se as ações internas estiverem habilitadas, enquanto um objeto estiver no estado 'não suportado', o evento de recuperação para esse objeto será criado, mesmo que o 'evento de problema' não tenha sido criado para o objeto.
:::

Veja também: [Recebendo notificação sobre itens não suportados](/manual/config/notifications/unsupported_item)

[comment]: # ({/345e340c-d156b0a7})
