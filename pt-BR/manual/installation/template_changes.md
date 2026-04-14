[comment]: # ({40beb623-0a5cc230})
# 10 Alterações em templates

Esta página lista todas as alterações nos templates padrão que são fornecidos com o Zabbix.

Atualizar para a versão mais recente do Zabbix não atualizará automaticamente os templates utilizados.
Sugere-se modificar os templates em instalações existentes baixando os templates mais recentes do [repositório Git do Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates) e [importando](/manual/xml_export_import/templates#importing) manualmente para o Zabbix.

Se já existirem templates com os mesmos nomes, as opções *Excluir ausentes* devem ser marcadas ao importar para obter uma importação limpa.
Dessa forma, os itens antigos que não estão mais no template atualizado serão removidos (observe que isso significará perder o histórico desses itens antigos).

::: noteclassic
Informamos que, desde o Zabbix 6.0, todos os templates seguem um formato atualizado, o que pode impactar a importação de templates anteriores à 6.0. Para mais informações, consulte [Alterações em templates no 6.0](https://www.zabbix.com/documentation/6.0/en/manual/installation/template_changes#updated-template-format).
:::

[comment]: # ({/40beb623-0a5cc230})

[comment]: # ({1944ecf3-94950308})
## Alterações na 7.0.0

[comment]: # ({/1944ecf3-94950308})

[comment]: # ({1a693c05-6823b98b})
#### Novos templates

-   O template [Website by Browser](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/website_browser?at=refs%2Fheads%2Frelease%2F7.0) foi adicionado para monitoramento de sites e aplicações web complexas.

[comment]: # ({/1a693c05-6823b98b})

[comment]: # ({b157a2db-651539db})
#### Templates atualizados

-   Os templates [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0),
    [Remote Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server_remote?at=refs%2Fheads%2Frelease%2F7.0),
    [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0) e
    [Remote Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy_remote?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados de acordo com as [alterações](/manual/introduction/whatsnew700#concurrency-in-network-discovery) na descoberta de rede.
    O item/trigger para monitorar o processo discoverer (agora removido) foi substituído por itens/triggers para medir a utilização do processo discovery manager e discovery worker, respectivamente.
    Um novo item interno foi adicionado para monitorar a fila de descoberta.
-   O tipo do item `mongodb.version` do template [MongoDB node by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mongodb?at=refs%2Fheads%2Frelease%2F7.0) foi alterado de Item dependente para Zabbix agent.
-   O tipo do item `oracle.version` do template [Oracle by Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_agent2?at=refs%2Fheads%2Frelease%2F7.0) foi alterado de Item dependente para Zabbix agent.
-   Todos os templates que contêm widgets de dashboard foram atualizados de acordo com o recurso [Communication framework for widgets](/manual/introduction/whatsnew700#communication-framework-for-widgets).
    Os elementos [template dashboard widget](/manual/xml_export_import/templates#template-dashboard-widgets) foram atualizados para refletir as alterações nos campos dos widgets nos dashboards dos templates.
-   O template [Azure by HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado de acordo com as [alterações](/manual/introduction/whatsnew700#item-history-and-plain-text) no widget *Plain text*.
    Os elementos `name` e `fields` do [template dashboard widget](/manual/xml_export_import/templates#template-dashboard-widgets) foram atualizados para refletir a substituição do widget *Plain text* pelo widget *Item history*.

[comment]: # ({/b157a2db-651539db})

[comment]: # ({adc3a4ae-f98e58c2})
## Alterações na 7.0.1

[comment]: # ({/adc3a4ae-f98e58c2})

[comment]: # ({3322ae67-fe3d6906})
#### Novos templates

-   [Azure VM Scale Set por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0), um suplemento para o conjunto de templates Azure por HTTP.
-   [Jira Data Center por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/jira_datacenter_jmx?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar a integridade do Jira Data Center.

[comment]: # ({/3322ae67-fe3d6906})

[comment]: # ({ce1d900c-642a4671})
#### Templates atualizados

Os templates [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0), [Remote Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server_remote?at=refs%2Fheads%2Frelease%2F7.0), [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0) e [Remote Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy_remote?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados para melhorar a representação visual, transferindo as visualizações dos dados dos items dos gráficos para os widgets do dashboard e reagrupando as métricas exibidas.

[comment]: # ({/ce1d900c-642a4671})

[comment]: # ({5b38b405-247c5de7})
## Alterações na 7.0.2

[comment]: # ({/5b38b405-247c5de7})

[comment]: # ({fb597954-4f880b82})
#### Novos templates

-   [AWS Lambda por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/AWS/aws_function_lambda_http?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar métricas do AWS Lambda.

[comment]: # ({/fb597954-4f880b82})

[comment]: # ({554d18ec-84965674})
## Alterações na 7.0.4

[comment]: # ({/554d18ec-84965674})

[comment]: # ({d2b5f256-c263e18c})
#### Novos templates

-   [Repositório GitHub por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/github_http?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar repositórios GitHub.
-   [Relatórios Microsoft 365 por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/ms365_http?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar serviços Microsoft 365.

[comment]: # ({/d2b5f256-c263e18c})

[comment]: # ({29b8e034-0d23e798})
#### Templates atualizados

Os templates dentro dos conjuntos de templates [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware?at=refs%2Fheads%2Frelease%2F7.0) e [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados e complementados com várias melhorias, incluindo as seguintes:

-   novas regras de LLD "VMware overall health discovery" e "VMware alarm discovery", bem como novos dashboards para todos os templates VMware;
-   novos items sobre estatísticas de rede - como parte do template VMware Hypervisor;
-   novos items para obter informações sobre snapshots e triggers para espaço livre em disco, bem como uma atualização para o trigger “VM has been restarted” - como parte do template VMware Guest.

[comment]: # ({/29b8e034-0d23e798})

[comment]: # ({5c0e2159-fc787d58})
## Alterações na 7.0.5

[comment]: # ({/5c0e2159-fc787d58})

[comment]: # ({34652d36-36c1f0ac})
#### Novos templates

-   [Huawei OceanStor V6 por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/san/huawei_oceanstor_v6_snmp/README.md?at=release%2F7.0), um template para monitorar SAN Huawei OceanStor V6.

[comment]: # ({/34652d36-36c1f0ac})

[comment]: # ({71ecc911-fc1af4c6})
#### Templates atualizados

-   Em todos os [templates APC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/power/apc?at=refs%2Fheads%2Frelease%2F7.0), a regra de descoberta para pacotes de baterias externas defeituosas foi complementada com um filtro para evitar a criação de items não suportados.
-   Nos templates [MSSQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) e [MSSQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc?at=refs%2Fheads%2Frelease%2F7.0), um timeout foi adicionado e certas chaves de item foram ajustadas para aumentar a estabilidade do monitoramento.

[comment]: # ({/71ecc911-fc1af4c6})

[comment]: # ({a0e25058-74a04b2b})
## Alterações na 7.0.6

[comment]: # ({/a0e25058-74a04b2b})

[comment]: # ({7618cd22-2f61b4ac})
#### Novos templates

-   [Nutanix Prism Element por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/nutanix_http/README.md?at=release%2F7.0), um conjunto de templates que também inclui os templates *Nutanix Cluster Prism Element por HTTP* e *Nutanix Host Prism Element por HTTP*.

Além disso, vários templates de agent ativo foram adicionados para o monitoramento da pilha LAMP:

-   [Apache por Zabbix agent ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_agent_active/README.md?at=release%2F7.0)
-   [MySQL por Zabbix agent ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=release%2F7.0)
-   [MySQL por Zabbix agent 2 ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=release%2F7.0)
-   [Nginx por Zabbix agent ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/nginx_agent_active/README.md?at=release%2F7.0)
-   [PHP-FPM por Zabbix agent ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/php-fpm_agent_active/README.md?at=release%2F7.0)
-   [PostgreSQL por Zabbix agent ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent_active/README.md?at=release%2F7.0)
-   [PostgreSQL por Zabbix agent 2 ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2_active/README.md?at=release%2F7.0)

[comment]: # ({/7618cd22-2f61b4ac})

[comment]: # ({44b2ea3f-40c0b78a})
#### Templates atualizados

-   O template *VMware Hypervisor* dentro dos conjuntos de templates [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware/README.md?at=release%2F7.0) e [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn/README.md?at=release%2F7.0) foi atualizado com a opção de ser usado como um template independente.
-   [Proxmox VE por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/proxmox/README.md?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado com novos items e protótipos de trigger para uso de espaço em disco em containers LXC.
- No template [MSSQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc?at=refs%2Fheads%2Frelease%2F7.0), a consulta do contador de desempenho foi atualizada para melhorar a recuperação de dados. Tanto a documentação do template *MSSQL por ODBC* quanto do [MSSQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) foi revisada e atualizada.

[comment]: # ({/44b2ea3f-40c0b78a})

[comment]: # ({805545f4-3bdbef78})
## Alterações na 7.0.7

[comment]: # ({/805545f4-3bdbef78})

[comment]: # ({af53e80d-5c085323})
#### Templates atualizados

-   Todos os templates foram atualizados para reintroduzir os prefixos de nome de trigger que foram removidos no Zabbix 7.0.0.

[comment]: # ({/af53e80d-5c085323})

[comment]: # ({d8745cc7-ff1602a9})
## Alterações na 7.0.8

[comment]: # ({/d8745cc7-ff1602a9})

[comment]: # ({e57aa550-3f698ec0})
#### Novos templates

-   [Juniper MX por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/juniper_mx_snmp?at=refs%2Fheads%2Frelease%2F7.0), um template para a série Juniper MX.

[comment]: # ({/e57aa550-3f698ec0})

[comment]: # ({1a1894bd-37da737e})
## Alterações na 7.0.10

[comment]: # ({/1a1894bd-37da737e})

[comment]: # ({63f81ff8-55965a5c})
#### Novos templates

-   O conjunto de templates [Azure por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) foi complementado com o template *Azure SQL Managed Instance por HTTP*.
-   [Palo Alto PA-440 por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/paloalto/paloalto_pa440?at=refs%2Fheads%2Frelease%2F7.0), um template que utiliza items de script para coletar métricas usando a API PAN-OS XML.

[comment]: # ({/63f81ff8-55965a5c})

[comment]: # ({ca855228-657bae77})
#### Templates atualizados

-   Todos os templates [Dell HTTP e SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/server/dell?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados com melhorias, incluindo correções para items, macros e scripts.
-   Os templates [MSSQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc?at=refs%2Fheads%2Frelease%2F7.0) e [MSSQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_agent2?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados com filtros para incluir ou excluir membros de quorum descobertos por nome, bem como um filtro de serviço que permite filtrar por nome de cluster para excluir clusters vazios. Consulte [Alterações incompatíveis](/manual/installation/upgrade_notes_7010#mssql-zabbix-agent-2-plugin-update) para informações adicionais sobre *MSSQL por Zabbix agent 2*.

[comment]: # ({/ca855228-657bae77})

[comment]: # ({47cb92a5-2e63dfa6})
## Alterações na 7.0.11

[comment]: # ({/47cb92a5-2e63dfa6})

[comment]: # ({d164e37c-aea3c067})
#### Novos templates

-   O conjunto de templates [Azure por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) foi complementado com o template *Azure Microsoft SQL DTU Database por HTTP*.
-   O conjunto de templates [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0) foi complementado com os templates *Zabbix server health por Zabbix agent*, *Zabbix server health por Zabbix agent active*, e [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0) - com *Zabbix proxy health por Zabbix agent* e *Zabbix proxy health por Zabbix agent active*, permitindo o monitoramento de métricas internas do Zabbix via Zabbix agent.

[comment]: # ({/d164e37c-aea3c067})

[comment]: # ({3a9355c6-e1ccd73a})
#### Modelos atualizados

-   Os modelos nos conjuntos de modelos [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware/README.md?at=release%2F7.0) e [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn/README.md?at=release%2F7.0) foram atualizados com correções para protótipos de item de datastore. No modelo *VMware Guest*, um multiplicador de pré-processamento incorreto foi corrigido no item para utilização de rede de máquina virtual, e um problema foi corrigido na regra de descoberta para sistemas de arquivos montados.

[comment]: # ({/3a9355c6-e1ccd73a})

[comment]: # ({373c8924-31c5c9c3})
## Alterações na 7.0.12

[comment]: # ({/373c8924-31c5c9c3})

[comment]: # ({2e917711-d6bc78a2})
#### Novos templates

-   [Pure Storage FlashArray v1 e v2 por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/san/pure_storage_flasharray/README.md?at=release%2F7.0), um conjunto de templates para monitorar sistemas Pure Storage FlashArray.

[comment]: # ({/2e917711-d6bc78a2})

[comment]: # ({d1d0651b-62241cc2})
#### Templates atualizados

-   [MySQL por agent Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL por agent 2 Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL por agent ativo Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL por agent 2 ativo Zabbix](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0) e [MySQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados com uma correção para a fórmula de eficiência do buffer pool.
-   No template [MSSQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0), o item "Obter último backup" foi atualizado para excluir bancos de dados inexistentes da consulta.

[comment]: # ({/d1d0651b-62241cc2})

[comment]: # ({cd81b3ce-891e0e4d})
## Alterações na 7.0.13

[comment]: # ({/cd81b3ce-891e0e4d})

[comment]: # ({3e992da6-3bfe440f})
#### Novos templates

-   O conjunto de templates [Azure por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/azure_http?at=refs%2Fheads%2Frelease%2F7.0) foi complementado com o template *Azure Backup Jobs por HTTP*.

[comment]: # ({/3e992da6-3bfe440f})

[comment]: # ({cb9af73c-43c3da9b})
#### Templates atualizados

-   [PostgreSQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado para compatibilidade com o PostgreSQL 17 e agora utiliza a nova visualização do sistema `pg_stat_checkpointer` para estatísticas de checkpoint (anteriormente `pg_stat_bgwriter`).

[comment]: # ({/cb9af73c-43c3da9b})

[comment]: # ({40327fb3-685a2b34})
## Alterações na 7.0.14

[comment]: # ({/40327fb3-685a2b34})

[comment]: # ({e1ee2c1f-8d5c85a4})
#### Templates atualizados

-   [Oracle por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_odbc?at=refs%2Fheads%2Frelease%2F7.0) e [Oracle por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_agent2?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados para consultar estatísticas de PDB e tablespace usando o ID do container em vez do nome do container.

[comment]: # ({/e1ee2c1f-8d5c85a4})

[comment]: # ({5d14a3bb-6b3e6e44})
## Alterações na 7.0.17

[comment]: # ({/5d14a3bb-6b3e6e44})

[comment]: # ({ea0373da-a8278b7a})
#### Novos templates

-   [Cisco Secure Firewall Threat Defense por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/cisco/cisco_secure_ftd_http?at=refs%2Fheads%2Frelease%2F7.0), um template que fornece recursos de monitoramento para dispositivos Cisco Secure Firewall Threat Defense usando a REST API.

[comment]: # ({/ea0373da-a8278b7a})

[comment]: # ({89d739a4-2d4873f6})
#### Templates atualizados

-   O template *VMware Guest* dentro dos conjuntos de templates [VMware](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware?at=refs%2Fheads%2Frelease%2F7.0) e [VMware FQDN](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/vmware_fqdn?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado com um novo item *Boot time*.
    Este item agora substitui *Uptime of guest OS* no trigger *VM has been restarted* para evitar falsos positivos após migrações de máquinas virtuais, como vMotion.

[comment]: # ({/89d739a4-2d4873f6})

[comment]: # ({005bfc2b-051e400b})
## Alterações na 7.0.18

[comment]: # ({/005bfc2b-051e400b})

[comment]: # ({d7fa6fcf-5bc8d386})
#### Novos templates

-   O conjunto de templates [AWS por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/cloud/AWS/aws_http?at=refs%2Fheads%2Frelease%2F7.0) foi complementado com o template *AWS Backup Vault por HTTP*.

[comment]: # ({/d7fa6fcf-5bc8d386})

[comment]: # ({d9394500-dafe8664})
## Alterações na 7.0.19

[comment]: # ({/d9394500-dafe8664})

[comment]: # ({ca443842-8acab2a9})
#### Novos templates

-   [Aruba CX 8300s por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/aruba/aruba_cx8300s_snmp/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template que fornece monitoramento baseado em SNMP para a série de switches Aruba CX 8300.
-   [Ciena 3906 por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ciena/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar dispositivos Ciena 3906.
-   [Vyatta Virtual Router por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/vyatta_virtual_router?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar o roteador virtual Vyatta 1908e.

[comment]: # ({/ca443842-8acab2a9})

[comment]: # ({c94193ea-5987f74b})
#### Templates atualizados

-   [Huawei OceanStor Dorado por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/san/huawei_dorado_snmp?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado com detalhes sobre a cobertura do dispositivo.
-   Os conjuntos de templates [Zabbix server health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_server?at=refs%2Fheads%2Frelease%2F7.0) e [Zabbix proxy health](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/zabbix_proxy?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados com capacidades estendidas de monitoramento de throughput do pré-processador.

[comment]: # ({/c94193ea-5987f74b})

[comment]: # ({32ced93f-ad8a5fe3})
## Alterações na 7.0.20

[comment]: # ({/32ced93f-ad8a5fe3})

[comment]: # ({935dd01d-60bc8ba7})
#### Novos templates

-   [Stormshield SNS por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/stormshield_sns/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar dispositivos Stormshield Network Security (SNS) via SNMP.

[comment]: # ({/935dd01d-60bc8ba7})

[comment]: # ({df4f4cef-a0d539e0})
## Alterações na 7.0.22

[comment]: # ({/df4f4cef-a0d539e0})

[comment]: # ({cb60f66f-461f9dd2})
#### Novos templates

-   [Ribbon SBC Edge por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ribbon/ribbon_sbc_edge/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar dispositivos Ribbon SBC Edge (anteriormente SWe Lite) via HTTP.
-   [Ribbon SBC SWe Core por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ribbon/ribbon_sbc_swe_core/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar dispositivos SBC SWe Core via HTTP, e [Ribbon SBC SWe CE por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ribbon/ribbon_sbc_swe_core/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar instâncias Ribbon SBC SWe Call Engine (CE) via HTTP.
-   [VeloCloud SD-WAN Edge por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/velocloud_http/README.md?at=refs%2Fheads%2Frelease%2F7.0), um template para monitorar dispositivos VeloCloud SD-WAN Edge via HTTP.

[comment]: # ({/cb60f66f-461f9dd2})

[comment]: # ({0450e189-8d712570})
#### Templates atualizados

-   [MySQL por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL por Zabbix agent ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0), [MySQL por Zabbix agent 2 ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0) e [MySQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0) foram atualizados para suportar tanto `SHOW SLAVE STATUS` (sintaxe antiga) quanto `SHOW REPLICA STATUS` (nova sintaxe).
-   [VeloCloud SD-WAN por HTTP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/velocloud_http/README.md?at=refs%2Fheads%2Frelease%2F7.0), anteriormente *VMWare SD-WAN VeloCloud por HTTP*, foi renomeado e atualizado para alinhar-se à última plataforma VeloCloud SD-WAN.

[comment]: # ({/0450e189-8d712570})

[comment]: # ({f6765b5d-c83a591e})
## Alterações na 7.0.23

[comment]: # ({/f6765b5d-c83a591e})

[comment]: # ({c28a27e7-8787080b})
#### Modelos atualizados

-   [Ciena 3906 por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/ciena?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado para incluir itens de sistema de arquivos e carga da CPU.
-   [Vyatta Virtual Router por SNMP](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/net/vyatta_virtual_router?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado com novos itens de OID e melhorias no dashboard.

[comment]: # ({/c28a27e7-8787080b})









