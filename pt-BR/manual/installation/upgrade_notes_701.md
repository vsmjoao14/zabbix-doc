[comment]: # ({bedd8e7e-22873601})
# 12 Notas de atualização para 7.0.1

[comment]: # ({/bedd8e7e-22873601})

[comment]: # ({b7a15027-e6bd2985})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-e6bd2985})

[comment]: # ({ece415d6-9012edf5})
#### Falha do server com TimescaleDB após atualização da versão 7.0

Atualizar para o Zabbix 7.0.1 (ou posterior) a partir do Zabbix 7.0.0 com TimescaleDB resulta em uma falha do server.
Esse problema é causado por uma solução alternativa para um problema de compressão na tabela auditlog no Zabbix 7.0 que alterou irreversivelmente a política de compressão da tabela auditlog.

Veja [problemas conhecidos](/manual/installation/known_issues#server-crash-with-timescaledb-after-upgrade-from-7.0) para detalhes de como corrigir a tabela auditlog manualmente.

Observe que não deve haver tais problemas para atualizações de versões do Zabbix anteriores à 7.0 para a 7.0.1 (ou posterior).
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/ece415d6-9012edf5})

[comment]: # ({e69b2de0-47dea655})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar o [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe.
Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Consulte [problemas conhecidos](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) para obter detalhes sobre como corrigir esse problema manualmente **antes** de criar o backup.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões anteriores à 7.0 do Zabbix para a 7.0.5.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-47dea655})

[comment]: # ({d336b73c-08d65c3c})
## Outros

[comment]: # ({/d336b73c-08d65c3c})

[comment]: # ({5cbba840-d1d6b5e3})
#### Novo índice na tabela auditlog

Um novo índice foi adicionado à tabela `auditlog` para melhorar os tempos de resposta do banco de dados e do frontend ao filtrar registros por *ID do conjunto de registros* no [Log de auditoria](/manual/web_interface/frontend_sections/reports/audit_log).

Observe que usuários com grandes logs de auditoria podem experimentar tempos de atualização prolongados devido ao tamanho do banco de dados.

[comment]: # ({/5cbba840-d1d6b5e3})

[comment]: # ({b81b1264-8814f21f})
#### Versão mínima exigida do TimescaleDB

A versão mínima exigida do TimescaleDB agora é 2.13.0.

[comment]: # ({/b81b1264-8814f21f})

[comment]: # ({00b2946f-162dc06f})
#### O server será interrompido com banco de dados somente leitura

Um server Zabbix independente agora será interrompido se o banco de dados se tornar somente leitura.

[comment]: # ({/00b2946f-162dc06f})

[comment]: # ({df7a2c84-14671bdb})
## Items

[comment]: # ({/df7a2c84-14671bdb})

[comment]: # ({b3b524a7-2913900f})
#### Monitoramento de log de eventos do VMware

O item [vmware.eventlog](/manual/vm_monitoring/vmware_keys#vmware.eventlog) agora também retorna informações do usuário.

[comment]: # ({/b3b524a7-2913900f})

[comment]: # ({2723d030-47a151ed})
#### Desempenho do serviço DNS

O item [net.dns.perf](/manual/config/items/itemtypes/zabbix_agent/#net.dns.perf) agora retorna um tempo de resposta em vez de `0` quando o servidor DNS responde com um código de erro (por exemplo, `NXDOMAIN` ou `SERVFAIL`).

[comment]: # ({/2723d030-47a151ed})
