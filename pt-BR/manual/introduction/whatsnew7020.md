[comment]: # ({b2e1bf8f-e03ef403})
# 25 Novidades do Zabbix 7.0.20

**Atenção!** Não é recomendado atualizar para esta versão devido a [erros](/manual/installation/known_issues#known-issues-in-7.0.20) relacionados a gráficos e ao plugin MySQL do Zabbix agent 2.

[comment]: # ({/b2e1bf8f-e03ef403})

[comment]: # ({1c097f95-8b3f0169})
#### Suporte ao PostgreSQL 18

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o PostgreSQL agora é 18.X.

[comment]: # ({/1c097f95-8b3f0169})

[comment]: # ({44b7ec6c-55b7badf})
#### Suporte ao TimescaleDB 2.22

A [versão máxima suportada](/manual/installation/requirements#third-party-external-surrounding-software) para o TimescaleDB agora é 2.22.X.

[comment]: # ({/44b7ec6c-55b7badf})

[comment]: # ({0f968cb0-0479c005})
#### Plugin Redis — Suporte a TLS e validação em tempo de inicialização

O suporte a TLS foi adicionado ao [plugin Redis](/manual/appendix/config/zabbix_agent2_plugins/redis_plugin) para o Zabbix agent 2.

A validação da configuração TLS do plugin em tempo de inicialização foi implementada e as mensagens de validação/erro foram aprimoradas.
Uma lógica de configuração inválida (por exemplo: usar o tipo de conexão `verify_full` sem especificar `TLSCAFile`) pode impedir o Zabbix agent 2 de iniciar.

[comment]: # ({/0f968cb0-0479c005})

[comment]: # ({962c6f2b-9afd74cd})
#### Templates

Para alterações em templates existentes e informações sobre novos templates, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.20).

[comment]: # ({/962c6f2b-9afd74cd})
