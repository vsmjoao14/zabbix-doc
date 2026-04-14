[comment]: # ({8a3c6904-c2c6d4a4})
# 30 Novidades no Zabbix 7.0.25

[comment]: # ({/8a3c6904-c2c6d4a4})

[comment]: # ({591855f2-b424b3b5})
#### Integrações de webhook

-   Uma nova integração permite vincular o Zabbix ao [IBM Maximo Service Request](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/maximo_service_request/README.md?at=refs%2Fheads%2Frelease%2F7.0) usando o tipo de mídia [webhook](/manual/config/notifications/media/webhook) do Zabbix.
-   O [tipo de mídia GLPI webhook](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0) foi atualizado para suportar a API RESTful v2 com autorização OAuth2 (habilitada por padrão), suporte opcional à API REST legada v1 via flag de configuração, criação de tickets para eventos de problema e mapeamento de urgência configurável pelo usuário.

[comment]: # ({/591855f2-b424b3b5})

[comment]: # ({ae82a05f-4ac93d1b})
#### Suporte ao MySQL 9.6

A [versão suportada](/manual/installation/requirements#thirdparty-external-surrounding-software) máxima para o MySQL agora é 9.6.X.

[comment]: # ({/ae82a05f-4ac93d1b})

[comment]: # ({3c210dee-e93ce8d1})
#### Suporte ao TimescaleDB 2.26

A [versão máxima suportada](/manual/installation/requirements#thirdparty-external-surrounding-software) para o TimescaleDB agora é 2.26.X.

[comment]: # ({/3c210dee-e93ce8d1})

[comment]: # ({77ca6de0-21ccc143})
#### Suporte ao PHP 8.5

A [versão máxima suportada](/manual/installation/requirements#frontend) para o PHP agora é 8.5.

[comment]: # ({/77ca6de0-21ccc143})

[comment]: # ({504a2211-ddfc9d91})
#### Suporte ao MariaDB 12.2

A [versão suportada](/manual/installation/requirements#third-party-external-surrounding-software) máxima para o MariaDB agora é 12.2.X.

[comment]: # ({/504a2211-ddfc9d91})
