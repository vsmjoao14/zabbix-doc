[comment]: # ({5a504397-f6310e68})
# 24 Novidades do Zabbix 7.0.19

[comment]: # ({/5a504397-f6310e68})

[comment]: # ({f6a3fb8d-49ed7bc4})
#### Suporte ao nome TNS para o plugin Oracle

O suporte nativo ao nome TNS do Oracle foi adicionado ao plugin Oracle no Zabbix agent 2. A chave TNS ou o valor TNS podem ser especificados no nível dos [parâmetros da chave do item](/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2#oracleping) ou na [configuração do plugin](/manual/appendix/config/zabbix_agent2_plugins/oracle_plugin) (para sessão nomeada ou parâmetros padrão).

O suporte ao nome TNS permite a descrição da conexão em um ambiente de banco de dados em cluster com um único host Zabbix. Para mais informações, consulte o [readme do plugin Oracle](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/plugins/oracle/README.md?at=release%2F7.0).

[comment]: # ({/f6a3fb8d-49ed7bc4})

[comment]: # ({666c40e9-9f2be1e9})
#### Aumento do tempo limite máximo para o zabbix_get e zabbix_js

O valor máximo para o parâmetro `timeout` das utilitários de linha de comando [zabbix_get](/manual/concepts/get) e [zabbix_js](/manual/concepts/js) foi aumentado para 600 segundos.

[comment]: # ({/666c40e9-9f2be1e9})

[comment]: # ({8f132ed9-55b7badf})
#### Suporte ao MariaDB 12.0

A [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) máxima para o MariaDB agora é 12.0.X.

[comment]: # ({/8f132ed9-55b7badf})

[comment]: # ({dafe171d-6218ee18})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.19).

[comment]: # ({/dafe171d-6218ee18})

[comment]: # ({58e38331-1610517e})
#### Destacar toda a linha na visualização de Problemas e no widget de Problemas

A opção *Destacar toda a linha* agora está disponível na visualização não compacta de [Monitoramento > Problemas](/manual/web_interface/frontend_sections/monitoring/problems#overview) e no widget de painel [Problemas](/manual/web_interface/frontend_sections/dashboards/widgets/problems).

[comment]: # ({/58e38331-1610517e})

