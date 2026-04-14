[comment]: # ({99001c2a-59713b54})
# 10 Novidades do Zabbix 7.0.5

Veja as [alterações incompatíveis](/manual/installation/upgrade_notes_705#breaking_changes) para esta versão.

[comment]: # ({/99001c2a-59713b54})

[comment]: # ({9f40da6e-3a9275b7})
#### Item interno para monitoramento do gerenciador de alta disponibilidade

O processo `ha manager` (gerenciador de alta disponibilidade) agora pode ser monitorado pelo [item interno](/manual/config/items/itemtypes/internal#process) zabbix[process*].

[comment]: # ({/9f40da6e-3a9275b7})

[comment]: # ({91535810-5e86b129})
#### Renovação automática de token HashiCorp

Para [segredos do vault](/manual/config/secrets/hashicorp) do HashiCorp, a renovação automática de tokens de serviço e tokens de serviço periódicos agora é suportada. Se o Zabbix detectar que um token é renovável, ele continuará renovando-o automaticamente até que o TTL máximo do token seja atingido ou, no caso de tokens de serviço periódicos, indefinidamente.

[comment]: # ({/91535810-5e86b129})

[comment]: # ({2d68dc89-775086b2})
#### Seleção de item binário para exportação

A seleção de item binário agora é suportada ao configurar um [conector](/manual/config/export/streaming#configuration).

[comment]: # ({/2d68dc89-775086b2})

[comment]: # ({01150692-6c448325})
#### Templates

Para novos templates e alterações em templates existentes, consulte [Alterações em templates](/manual/installation/template_changes#changes-in-7.0.5).

[comment]: # ({/01150692-6c448325})
