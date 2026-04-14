[comment]: # ({74a22615-254ce993})
# 14 Notas de atualização para 7.0.3

[comment]: # ({/74a22615-254ce993})

[comment]: # ({b7a15027-219807e4})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-219807e4})

[comment]: # ({e69b2de0-0fa4cf9d})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar o [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe.
Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Consulte [problemas conhecidos](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) para obter detalhes sobre como corrigir esse problema manualmente **antes** de criar o backup.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões do Zabbix anteriores à 7.0 para a 7.0.5.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-0fa4cf9d})

[comment]: # ({d336b73c-5f1f68cb})
## Outros

[comment]: # ({/d336b73c-5f1f68cb})

[comment]: # ({c573f2b8-54bd3d18})
#### Patch do banco de dados removendo índice redundante

Um patch opcional do banco de dados foi adicionado para remover um índice redundante `userdirectory_usrgrp_3` durante a atualização.

[comment]: # ({/c573f2b8-54bd3d18})
