[comment]: # ({30ccb8b9-5ec0c7f0})
# 6 O que há de novo no Zabbix 7.0.1

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_701#breaking_changes) para esta versão.

[comment]: # ({/30ccb8b9-5ec0c7f0})

[comment]: # ({df7a2c84-b189cf87})
## Items

[comment]: # ({/df7a2c84-b189cf87})

[comment]: # ({b3b524a7-4aa20d72})
#### Monitoramento do log de eventos do VMware

O item [vmware.eventlog](/manual/vm_monitoring/vmware_keys#vmware.eventlog) agora também retorna informações do usuário.

[comment]: # ({/b3b524a7-4aa20d72})

[comment]: # ({2723d030-eb3b2d28})
#### Desempenho do serviço DNS

O item [net.dns.perf](/manual/config/items/itemtypes/zabbix_agent/#net.dns.perf) agora retorna um tempo de resposta em vez de `0` quando o servidor DNS responde com um código de erro (por exemplo, `NXDOMAIN` ou `SERVFAIL`).

[comment]: # ({/2723d030-eb3b2d28})

[comment]: # ({aba3e3da-398808fd})
#### Pré-processamento JavaScript mais seguro

A função JavaScript [atob](/manual/config/items/preprocessing/javascript/javascript_objects#global-javscript-functions) agora retorna um array de inteiros sem sinal de 8 bits em vez de uma string decodificada.

[comment]: # ({/aba3e3da-398808fd})

[comment]: # ({dcd54eb1-a6fc8de0})
## Frontend

[comment]: # ({/dcd54eb1-a6fc8de0})

[comment]: # ({17c54d47-21772542})
#### Opções visuais do gráfico de pizza

Com o widget [*Pie chart*](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart#displaying-options) configurado para exibir um gráfico de rosca, agora é possível configurar o parâmetro *Stroke width* - a largura da borda do setor do gráfico.

Além disso, ao passar o mouse sobre um setor, ele agora se expande para fora para um efeito visual mais suave, substituindo o comportamento anterior de destacar o setor.

[comment]: # ({/17c54d47-21772542})

[comment]: # ({af115c3b-70fb0ad8})
#### Opções de fonte de dados para Gráfico de pizza e Gráfico

Os conjuntos de dados do tipo "Lista de items" para os widgets [*Gráfico*](/manual/web_interface/frontend_sections/dashboards/widgets/graph#data-set) e [*Gráfico de pizza*](/manual/web_interface/frontend_sections/dashboards/widgets/pie_chart#data-set) agora suportam a seleção de widgets compatíveis como [fonte de dados](/manual/web_interface/frontend_sections/dashboards/widgets#dynamic-parameters) para items.

[comment]: # ({/af115c3b-70fb0ad8})

[comment]: # ({c5aa0846-27c969c8})
## Templates

[comment]: # ({/c5aa0846-27c969c8})

[comment]: # ({18582fd5-7566f5b7})
Para novos templates e alterações em templates existentes, consulte [Alterações de templates](/manual/installation/template_changes#changes-in-7.0.1).

[comment]: # ({/18582fd5-7566f5b7})

[comment]: # ({58cdb1db-77b04b84})
## Bancos de dados

[comment]: # ({/58cdb1db-77b04b84})

[comment]: # ({dd226cf7-ee4d11aa})
#### Suporte ao MySQL 8.4

A versão máxima [suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o MySQL agora é 8.4.X.

[comment]: # ({/dd226cf7-ee4d11aa})

[comment]: # ({2a1871a4-12e5bf66})
#### Suporte ao MariaDB 11.4

A [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) máxima para o MariaDB agora é 11.4.X.

[comment]: # ({/2a1871a4-12e5bf66})

[comment]: # ({a5b8f0a9-1883ad86})
#### Suporte ao TimescaleDB 2.15

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.15.X.

[comment]: # ({/a5b8f0a9-1883ad86})
