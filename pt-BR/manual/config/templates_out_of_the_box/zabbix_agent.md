[comment]: # ({7a711535-aae66dcf})
# 1 Operação do template do Zabbix agent

Etapas para garantir a operação correta dos templates que coletam métricas com o [Zabbix agent](/manual/concepts/agent):

1. Certifique-se de que o Zabbix agent está instalado no host. Para checagens ativas, também certifique-se de que o endereço do Zabbix server/proxy está adicionado ao parâmetro 'ServerActive' no [arquivo de configuração](/manual/appendix/config/zabbix_agentd#serveractive) do agent.
2. [Vincule](/manual/config/templates/linking#linking-a-template) o template ao host de destino (se o template não estiver disponível na sua instalação do Zabbix, talvez seja necessário [importar](/manual/config/templates_out_of_the_box#template-upgrade) o template primeiro).
3. Se necessário, ajuste os valores das macros do template.
4. Configure a instância monitorada para permitir o compartilhamento de dados com o Zabbix.

Uma descrição detalhada do template, incluindo a lista completa de macros, items e triggers, está disponível no arquivo README do template (acessível clicando no nome do template).

Os seguintes templates estão disponíveis:

-   [Apache por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Apache por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/apache_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [HAProxy por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/haproxy_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [IIS por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/iis_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [IIS por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/iis_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Microsoft Exchange Server 2016 por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/exchange/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Microsoft Exchange Server 2016 por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/exchange_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MySQL por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MySQL por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Nginx por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/nginx_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Nginx por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/nginx_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PHP-FPM por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/php-fpm_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PHP-FPM por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/php-fpm_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PostgreSQL por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PostgreSQL por Zabbix agent active](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [RabbitMQ cluster por Zabbix agent](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/rabbitmq_agent/README.md?at=refs%2Fheads%2Frelease%2F7.0)

[comment]: # ({/7a711535-aae66dcf})
