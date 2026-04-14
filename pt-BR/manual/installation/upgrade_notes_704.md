[comment]: # ({cf294fa5-3338d031})
# 15 Notas de atualização para 7.0.4

[comment]: # ({/cf294fa5-3338d031})

[comment]: # ({b7a15027-ccef04e3})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-ccef04e3})

[comment]: # ({5e8d1de2-2ac1b413})
#### Alterações na resolução de certas macros internas

O comportamento de resolução das macros `{HOST.CONN}`, `{HOST.DNS}`, `{HOST.IP}`, `{EVENT.CAUSE.*}`, `{EVENT.TAGS.*}` e `{EVENT.SYMPTOMS}` foi corrigido para garantir consistência com outras macros internas. Agora, elas serão resolvidas como `*UNKNOWN*` se ocorrer um erro ao avaliar seu valor.

Como resultado dessa alteração, para garantir o funcionamento adequado, é necessário atualizar os tipos de mídia para as seguintes integrações: [iTop](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/itop?at=refs%2Fheads%2Frelease%2F7.0), [Jira Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/jira_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [ManageEngine ServiceDesk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/manageengine_servicedesk?at=refs%2Fheads%2Frelease%2F7.0), [SolarWinds Service Desk](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/solarwinds?at=refs%2Fheads%2Frelease%2F7.0).

Essa alteração também pode afetar quaisquer scripts personalizados ou integrações que utilizem as macros mencionadas acima.

[comment]: # ({/5e8d1de2-2ac1b413})

[comment]: # ({e69b2de0-91abde36})
#### Erro de restauração do banco de dados com PostgreSQL/TimescaleDB após atualização da versão 7.0.0-7.0.4

Usar o [`pg_restore`](https://www.postgresql.org/docs/current/app-pgrestore.html) para restaurar um backup do PostgreSQL ou TimescaleDB criado no Zabbix 7.0.0-7.0.4 resultará em um erro de função `base36_decode` ausente, fazendo com que a restauração falhe.
Esse erro ocorre ao restaurar um backup criado com [`pg_dump`](https://www.postgresql.org/docs/current/app-pgdump.html).

Veja [problemas conhecidos](/manual/installation/known_issues#database-restore-error-with-postgresqltimescaledb-after-upgrade-from-7.0.0-7.0.4) para detalhes sobre como corrigir esse problema manualmente **antes** de criar o backup.

Se você ainda não atualizou para o Zabbix 7.0.0, observe que não deve haver tais problemas para atualizações de versões anteriores ao Zabbix 7.0 para a 7.0.5.
Para instruções de atualização, consulte [Atualizando o schema do TimescaleDB](/manual/appendix/install/timescaledb#upgrading-timescaledb-schema).

[comment]: # ({/e69b2de0-91abde36})

[comment]: # ({f5514ff0-bd220e47})
## Requisitos

[comment]: # ({/f5514ff0-bd220e47})

[comment]: # ({88f64c99-30b36451})
#### libevent 2.0.10 necessário

A versão mínima necessária do libevent foi aumentada para 2.0.10.

[comment]: # ({/88f64c99-30b36451})

[comment]: # ({58cdb1db-b072cfd3})
## Bancos de dados

[comment]: # ({/58cdb1db-b072cfd3})

[comment]: # ({9454a08e-d25e06c0})
#### Alterações no banco de dados

Um problema de lentidão na clonagem de template foi resolvido com a adição de índices para o campo uuid. Essa alteração pode causar longos tempos de atualização em grandes conjuntos de dados.

[comment]: # ({/9454a08e-d25e06c0})

[comment]: # ({28af011a-4bb7022f})
#### Novo índice na tabela auditlog

Um novo índice foi adicionado à tabela `auditlog` para melhorar os tempos de resposta do banco de dados e do frontend ao filtrar registros por *IP* no [Log de auditoria](/manual/web_interface/frontend_sections/reports/audit).

Observe que usuários com grandes logs de auditoria podem experimentar tempos de atualização prolongados devido ao tamanho do banco de dados.

[comment]: # ({/28af011a-4bb7022f})

[comment]: # ({b689cc51-dc708914})
## Processos

[comment]: # ({/b689cc51-dc708914})

[comment]: # ({7c4e8c0e-f3597d45})
#### Problemas não são mais armazenados em cache sem serviços habilitados

O gerenciador de serviços não armazena mais problemas em cache se não houver serviços habilitados.

O gerenciador de serviços verificará se há serviços habilitados no cache de configuração durante a inicialização e armazenará problemas em cache apenas se houver serviços habilitados; ele também detectará quando o primeiro serviço for adicionado/o último serviço removido e inicializará/liberará o cache de problemas.

[comment]: # ({/7c4e8c0e-f3597d45})
