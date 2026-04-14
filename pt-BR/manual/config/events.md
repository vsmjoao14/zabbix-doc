[comment]: # ({b3be4bfe-b4b0e364})
# 4 Eventos

[comment]: # ({/b3be4bfe-b4b0e364})

[comment]: # ({32896759-3825c91b})
#### Visão geral

Existem vários tipos de eventos gerados no Zabbix:

-   eventos de trigger - sempre que um trigger muda seu status
    (*OK→PROBLEM→OK*)
-   eventos de serviço - sempre que um serviço muda seu status
    (*OK→PROBLEM→OK*)
-   eventos de descoberta - quando hosts ou serviços são detectados
-   eventos de autorregistro - quando agentes ativos são registrados automaticamente pelo server
-   eventos internos - quando um item/regra de descoberta de baixo nível se torna não suportado ou um trigger entra em estado desconhecido

Os eventos são marcados com data e hora e podem ser a base de ações como envio de e-mail de notificação, etc.

Para visualizar detalhes dos eventos no frontend, vá para *Monitoramento* → *Problemas*. Lá você pode clicar na data e hora do evento para visualizar detalhes de um evento.

Mais informações estão disponíveis em:

-   [eventos de trigger](/manual/config/events/trigger_events)
-   [outras fontes de eventos](/manual/config/events/sources)

[comment]: # ({/32896759-3825c91b})
