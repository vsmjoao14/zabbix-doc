[comment]: # ({8a3c6904-c2c6d4a4})
# 30 What's new in Zabbix 7.0.25

[comment]: # ({/8a3c6904-c2c6d4a4})

[comment]: # ({591855f2-b424b3b5})
#### Webhook integrations

-   A new integration enables linking Zabbix to [IBM Maximo Service Request](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/maximo_service_request/README.md?at=refs%2Fheads%2Frelease%2F7.0) using the Zabbix [webhook](/manual/config/notifications/media/webhook) media type.
-   The [GLPI webhook media type](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/media/glpi/README.md?at=refs%2Fheads%2Frelease%2F7.0) has been updated to support the RESTful API v2 with OAuth2 authorization (enabled by default), optional legacy REST API v1 support via configuration flag, ticket creation for problem events, and user-configurable urgency mapping.

[comment]: # ({/591855f2-b424b3b5})

[comment]: # ({ae82a05f-4ac93d1b})
#### MySQL 9.6 support

The maximum [supported version](/manual/installation/requirements#thirdparty-external-surrounding-software) for MySQL is now 9.6.X.

[comment]: # ({/ae82a05f-4ac93d1b})

[comment]: # ({3c210dee-e93ce8d1})
#### TimescaleDB 2.26 support

The maximum [supported version](/manual/installation/requirements#thirdparty-external-surrounding-software) for TimescaleDB is now 2.26.X.

[comment]: # ({/3c210dee-e93ce8d1})

[comment]: # ({77ca6de0-21ccc143})
#### PHP 8.5 support

The maximum [supported version](/manual/installation/requirements#frontend) for PHP is now 8.5.

[comment]: # ({/77ca6de0-21ccc143})

[comment]: # ({504a2211-ddfc9d91})
#### MariaDB 12.2 support

The maximum [supported version](/manual/installation/requirements#third-party-external-surrounding-software) for MariaDB is now 12.2.X.

[comment]: # ({/504a2211-ddfc9d91})
