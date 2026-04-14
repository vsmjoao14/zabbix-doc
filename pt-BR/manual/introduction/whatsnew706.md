[comment]: # ({39b75ea0-bc1eac2c})
# 11 Novidades do Zabbix 7.0.6

[comment]: # ({/39b75ea0-bc1eac2c})

[comment]: # ({4d9e19a7-6c62872e})
#### Suporte ao TimescaleDB 2.17

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.17.X.

[comment]: # ({/4d9e19a7-6c62872e})

[comment]: # ({f616f683-7a505ed8})
#### Suporte ao PostgreSQL 17

O PostgreSQL 17 agora é [suportado](/manual/installation/requirements#third-party-external-surrounding-software).

[comment]: # ({/f616f683-7a505ed8})

[comment]: # ({264acb8b-b1b16eb8})
#### Cálculo do estado do poller assíncrono

Os pollers assíncronos agora são considerados ocupados se atingirem o limite definido pelo parâmetro de configuração MaxConcurrentChecksPerPoller do [server](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller)/[proxy](/manual/appendix/config/zabbix_proxy#maxconcurrentchecksperpoller).
A utilização dos processos de poller pode ser monitorada com o item interno [zabbix[process,,,]](/manual/config/items/itemtypes/internal#process).

[comment]: # ({/264acb8b-b1b16eb8})

[comment]: # ({180d33f2-89ab50a2})
#### StartPreprocessors padrão aumentado

O valor padrão do parâmetro de configuração StartPreprocessors do [server](/manual/appendix/config/zabbix_server#startpreprocessors)/[proxy](/manual/appendix/config/zabbix_proxy#startpreprocessors) foi aumentado de 3 para 16.
Para aproveitar ao máximo os recursos disponíveis, o número de instâncias pré-iniciadas de threads de trabalho de pré-processamento deve ser definido para pelo menos corresponder ao número de núcleos de CPU disponíveis.
Se as tarefas de pré-processamento não forem limitadas pela CPU e envolverem solicitações de rede frequentes, é recomendada a configuração de trabalhadores adicionais.

[comment]: # ({/180d33f2-89ab50a2})

[comment]: # ({65b427a7-ecdd4929})
#### Nomes de instância MSSQL suportados no plugin agent 2

Agora é possível especificar nomes de instância MSSQL como parte da string de conexão em items do plugin MSSQL agent 2, por exemplo:

    mssql.custom.query[sqlserver://localhost/InstanceName,...]

Observe que, neste caso, **nenhuma porta** deve ser especificada. Se a porta for especificada, o nome da instância será ignorado e a porta especificada será usada para conexão.

[comment]: # ({/65b427a7-ecdd4929})

[comment]: # ({56523e48-c9a02fb6})
#### Consulta de contador de desempenho atualizada no plugin MSSQL agent 2

A [consulta de contador de desempenho](https://git.zabbix.com/projects/AP/repos/mssql/browse/plugin/queries/perfcounter.get.sql?at=refs%2Fheads%2Frelease%2F7.0) do plugin MSSQL agent 2 foi atualizada, resolvendo problemas na recuperação de dados de instâncias MSSQL sem nome (padrão).

[comment]: # ({/56523e48-c9a02fb6})

[comment]: # ({ec3472b6-e8632ce8})
#### Número máximo de linhas em widgets

O número máximo de linhas que podem ser exibidas foi aumentado de 100 para **1000** em vários widgets do dashboard:

-   Log de ações
-   Histórico de item
-   Problemas
-   Principais hosts
-   Principais triggers

1000 agora é o valor do parâmetro ZBX_MAX_WIDGET_LINES nas [definições](/manual/web_interface/definitions) do frontend.

[comment]: # ({/ec3472b6-e8632ce8})

[comment]: # ({8a26b8a4-91f9941d})
#### Templates

Para novos templates e alterações em templates existentes, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.6).

[comment]: # ({/8a26b8a4-91f9941d})
