[comment]: # ({0b889052-71b67270})
# 17 Notas de atualização para 7.0.6

[comment]: # ({/0b889052-71b67270})

[comment]: # ({264acb8b-c1bbacc6})
#### Cálculo do estado do poller assíncrono

Os pollers assíncronos agora são considerados ocupados se atingirem o limite definido pelo parâmetro de configuração MaxConcurrentChecksPerPoller do [server](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller)/[proxy](/manual/appendix/config/zabbix_proxy#maxconcurrentchecksperpoller).
A utilização dos processos de poller pode ser monitorada com o item interno [zabbix[process,,,]](/manual/config/items/itemtypes/internal#process).

[comment]: # ({/264acb8b-c1bbacc6})

[comment]: # ({180d33f2-4b0c9b78})
#### StartPreprocessors padrão aumentado

O valor padrão do parâmetro de configuração StartPreprocessors do [server](/manual/appendix/config/zabbix_server#startpreprocessors)/[proxy](/manual/appendix/config/zabbix_proxy#startpreprocessors) foi aumentado de 3 para 16.
Para aproveitar ao máximo os recursos disponíveis, o número de instâncias pré-iniciadas de threads de trabalho de pré-processamento deve ser definido para corresponder pelo menos ao número de núcleos de CPU disponíveis.
Se as tarefas de pré-processamento não forem limitadas pela CPU e envolverem solicitações de rede frequentes, é recomendada a configuração de trabalhadores adicionais.

[comment]: # ({/180d33f2-4b0c9b78})

