[comment]: # ({06a651a7-ab6df1ee})
# 33 Notas de atualização para 7.0.22

[comment]: # ({/06a651a7-ab6df1ee})

[comment]: # ({b7a15027-684ec05b})
## Mudanças incompatíveis

[comment]: # ({/b7a15027-684ec05b})

[comment]: # ({b4a39b4d-f9b2cce3})
#### Permissões restritas para arquivos de log

Os arquivos de log dos componentes do Zabbix agora são criados com permissões de leitura e gravação apenas para o proprietário do arquivo.
Além disso, os arquivos são legíveis pelo grupo do proprietário.
Todas as outras permissões são negadas.

No Linux, essa alteração é de permissões 0666 para 0640.
A alteração afeta os arquivos de log do server, proxy e agent do Zabbix.
As permissões para os arquivos de log do agent 2 do Zabbix foram atualizadas de 0644 para 0640 (removendo a permissão de leitura para outros).

Além disso, vários **outros arquivos** agora são criados com permissões 0640:

-   Arquivos pid UNIX para processos do Zabbix
-   Arquivos de [exportação de dados](/manual/appendix/install/real_time_export)
-   [Arquivos temporários](/manual/config/items/itemtypes/simple_checks) para verificações `icmpping*`
-   Arquivos [log persistent](/manual/config/items/itemtypes/log_items#notes-on-persistent-files-for-log-items)

[comment]: # ({/b4a39b4d-f9b2cce3})

[comment]: # ({d336b73c-d9c132ec})
## Outros

[comment]: # ({/d336b73c-d9c132ec})

[comment]: # ({371476da-e0a0f8af})
#### Consultas de status de replicação do MySQL tratadas pelo Zabbix agent 2

O [plugin MySQL do Zabbix agent 2](/manual/appendix/config/zabbix_agent2_plugins/mysql_plugin) agora suporta tanto `SHOW SLAVE STATUS` quanto `SHOW REPLICA STATUS`.
O plugin seleciona e executa automaticamente a instrução apropriada dependendo da versão do servidor e retorna o resultado no formato JSON usual.

Itens do agent 2 como [`mysql.replication.discovery`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#mysql.replication.discovery) e [`mysql.replication.get_slave_status`](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#mysql.replication.get.slave.status) funcionam com servidores que usam `SHOW SLAVE STATUS` ou `SHOW REPLICA STATUS`.
Não são necessárias alterações nos itens existentes do agent 2 ou nos templates do agent 2.

[comment]: # ({/371476da-e0a0f8af})

[comment]: # ({b1dfb931-810428c6})
#### Versão mínima do Go suportada

A versão mínima do Go suportada foi elevada de 1.23 para 1.24.10.

Se você compilou anteriormente o [agent 2](/manual/concepts/agent2) do Zabbix, [plugins carregáveis](/manual/extensions/plugins#loadable-plugins) do agent 2 ou o [serviço web](/manual/concepts/web_service) a partir do código-fonte usando uma versão do Go anterior à 1.24.10, é recomendável recompilar esses componentes usando uma [versão do Go suportada](/manual/installation/requirements#agent-2) para receber as últimas atualizações de segurança e correções de bugs.
Os componentes compilados com uma versão mais antiga do Go continuarão funcionando, mas [atualizá-los](/manual/installation/upgrade/sources#agent-upgrade-process) exigirá um ambiente Go mais recente.

[comment]: # ({/b1dfb931-810428c6})

[comment]: # ({103de41e-fe999d7e})
#### Incluir arquivos ou pastas na configuração do serviço web

O parâmetro [Include](/manual/appendix/config/zabbix_web_service#include) foi adicionado ao arquivo de configuração do serviço web do Zabbix. Este parâmetro permite incluir arquivos individuais ou todos os arquivos em um diretório na configuração.

[comment]: # ({/103de41e-fe999d7e})
