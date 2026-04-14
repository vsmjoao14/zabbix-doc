[comment]: # ({6b2d9baf-1bd9e66f})
# 13 Notas de atualização para 7.0.2

[comment]: # ({/6b2d9baf-1bd9e66f})

[comment]: # ({b7a15027-49f0b2ec})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-49f0b2ec})

[comment]: # ({982e3436-9afd8363})
#### Histórico de dados binários convertido para hypertable no TimescaleDB

A tabela `history_bin` foi convertida para hypertable no TimescaleDB para se beneficiar do particionamento automático por tempo (1 dia por padrão) e melhor desempenho.

Para atualizar com sucesso instalações existentes, consulte [Atualizando o esquema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

Veja também: [Versões do TimescaleDB suportadas](/manual/installation/requirements#third-party-external-surrounding-software)

[comment]: # ({/982e3436-9afd8363})

[comment]: # ({e69b2de0-b7e1210c})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe.
Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Consulte [problemas conhecidos](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) para obter detalhes sobre como corrigir esse problema manualmente **antes** de criar o backup.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões do Zabbix anteriores à 7.0 para a 7.0.5.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-b7e1210c})
