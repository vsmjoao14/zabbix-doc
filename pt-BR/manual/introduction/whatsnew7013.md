[comment]: # ({29d23bec-e03ef403})
# 18 Novidades no Zabbix 7.0.13

[comment]: # ({/29d23bec-e03ef403})

[comment]: # ({663db89e-8b3f0169})
#### Suporte ao TimescaleDB 2.19

A [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) máxima para o TimescaleDB agora é 2.19.X.

[comment]: # ({/663db89e-8b3f0169})

[comment]: # ({eb9bc612-f7a478e4})
#### Plugin PostgreSQL para o Zabbix agent 2 atualizado

O [plugin PostgreSQL para o Zabbix agent 2](https://git.zabbix.com/projects/AP/repos/postgresql/browse/README.md?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado para compatibilidade com o PostgreSQL 17 e agora utiliza a nova visão de sistema `pg_stat_checkpointer` para estatísticas de checkpoint (anteriormente `pg_stat_bgwriter`).

[comment]: # ({/eb9bc612-f7a478e4})

[comment]: # ({d105f2ce-4c0a600f})
#### Descoberta de datastore VMware

O item [vmware.datastore.discovery[]](/manual/vm_monitoring/vmware_keys#vmware.datastore.discovery) agora suporta filtragem por ID exclusivo de hipervisor ou máquina virtual.

[comment]: # ({/d105f2ce-4c0a600f})

[comment]: # ({e351bcdd-f1a2331e})
#### Resolução de macro secreta

Os valores das [macros de usuário secretas](/manual/config/macros/secret_macros) agora permanecerão mascarados nos [locais](/manual/config/macros/secret_macros#unmasked-locations) que suportam a resolução de macro secreta se forem referenciados indiretamente.
Por exemplo, as macros internas {ITEM.KEY}, {ITEM.KEY<1-9>}, {LLDRULE.KEY} usadas em tipos de mídia (parâmetros de Script ou Webhook) serão resolvidas para chaves de item contendo macros secretas mascaradas, como `net.tcp.port[******,******]` em vez de `net.tcp.port[192.0.2.0,80]`.

[comment]: # ({/e351bcdd-f1a2331e})

[comment]: # ({bce4afbf-2f79ea93})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.13).

[comment]: # ({/bce4afbf-2f79ea93})
