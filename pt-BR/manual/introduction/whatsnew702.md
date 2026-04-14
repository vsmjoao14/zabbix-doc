[comment]: # ({9935d04e-fd24f930})
# 7 Novidades do Zabbix 7.0.2

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_702#breaking_changes) para esta versão.

[comment]: # ({/9935d04e-fd24f930})

[comment]: # ({58cdb1db-f623312b})
## Bancos de dados

[comment]: # ({/58cdb1db-f623312b})

[comment]: # ({f2fd06f4-a3bc7c22})
#### Suporte ao MySQL 9.0

A versão máxima [suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o MySQL agora é 9.0.X.

[comment]: # ({/f2fd06f4-a3bc7c22})

[comment]: # ({982e3436-20609ef5})
#### Histórico de dados binários convertido para hypertable no TimescaleDB

A tabela `history_bin` foi convertida para hypertable no TimescaleDB para se beneficiar do particionamento automático por tempo (1 dia por padrão) e melhor desempenho.

Para atualizar com sucesso instalações existentes, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

Veja também: [Versões suportadas do TimescaleDB](/manual/installation/requirements#third-party-external-surrounding-software)

[comment]: # ({/982e3436-20609ef5})

[comment]: # ({d487e933-d160794c})
## Macros

[comment]: # ({/d487e933-d160794c})

[comment]: # ({3e89200c-b75e0402})
#### Suporte a macro

A macro [{EVENT.UPDATE.STATUS}](/manual/appendix/macros/supported_by_location#events) agora é suportada em notificações e comandos de atualização de serviço.

[comment]: # ({/3e89200c-b75e0402})

[comment]: # ({c5aa0846-31f6b030})
## Templates

[comment]: # ({/c5aa0846-31f6b030})

[comment]: # ({6d41dc45-1301bfbb})
Para novos templates e alterações em templates existentes, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.2).

[comment]: # ({/6d41dc45-1301bfbb})

[comment]: # ({ddb0683d-507bb99a})
## Plugins

[comment]: # ({/ddb0683d-507bb99a})

[comment]: # ({46e656f0-08f4eab9})
Um repositório de exemplo foi criado e pode ser usado como ponto de partida para criar um plugin customizado carregável com o Zabbix agent 2.

Para mais informações, veja:

-   [Plugin de exemplo para o Zabbix agent 2](https://git.zabbix.com/projects/AP/repos/example/browse)
-   [Central do desenvolvedor](/devel/plugins)

[comment]: # ({/46e656f0-08f4eab9})
