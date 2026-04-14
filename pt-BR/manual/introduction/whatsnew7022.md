[comment]: # ({3dc45cb1-08919cab})
# 27 Novidades do Zabbix 7.0.22

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_7022#breaking-changes) para esta versão.

[comment]: # ({/3dc45cb1-08919cab})

[comment]: # ({d8a42b4e-5043ac55})
#### Suporte ao TimescaleDB 2.23

A [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) máxima para o TimescaleDB agora é 2.23.X.

[comment]: # ({/d8a42b4e-5043ac55})

[comment]: # ({08dfa287-7c6a6734})
#### Suporte ao MySQL 9.5

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o MySQL agora é 9.5.X.

[comment]: # ({/08dfa287-7c6a6734})

[comment]: # ({703d5516-6c32eb93})
#### Parâmetros de linha de comando expandidos para pacotes de instalação MSI do agent

Os pacotes de instalação MSI do agent Zabbix (tanto para o agent Zabbix quanto para o agent Zabbix 2) agora suportam os seguintes parâmetros ao realizar uma [instalação a partir da linha de comando](/manual/installation/install_from_packages/win_msi#installation-from-command-line):

-   `HOSTNAMEITEM` - especifica o item do agent Zabbix usado para obter o nome do host
-   `UNSAFEUSERPARAMETERS` - permite que todos os caracteres (por exemplo, \ ' " ` * ?) sejam passados como argumentos para parâmetros definidos pelo usuário
-   `STARTAGENTS` - especifica o número de instâncias `zabbix_agentd` pré-forked que processam verificações passivas
-   `DONOTSTART` - impede que o instalador MSI inicie o serviço do agent Zabbix
-   `SOURCEIP` - especifica o endereço IP de origem para conexões de saída para o server/proxy Zabbix, ou para conexões feitas ao executar determinados items (por exemplo, `web.page.get`, `net.tcp.port`)

[comment]: # ({/703d5516-6c32eb93})

[comment]: # ({6cdcedf9-38f27304})
#### Tempo limite máximo para itens de ping ICMP

Um tempo limite máximo possível de 600 segundos agora é aplicado aos itens [icmpping*](/manual/config/items/itemtypes/simple_checks#icmp-pings).

[comment]: # ({/6cdcedf9-38f27304})

[comment]: # ({7cb85670-8b3f0169})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.22).

[comment]: # ({/7cb85670-8b3f0169})
