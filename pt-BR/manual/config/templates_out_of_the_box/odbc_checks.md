[comment]: # ({29d0ee41-69d56449})
# 6 Operação do template ODBC

Etapas para garantir a operação correta de templates que coletam métricas via [monitoramento ODBC](/manual/config/items/itemtypes/odbc_checks):

1. Certifique-se de que o driver ODBC necessário está instalado no Zabbix server ou proxy.
2. [Vincule](/manual/config/templates/linking#linking-a-template) o template ao host de destino (se o template não estiver disponível na sua instalação do Zabbix, talvez seja necessário [importar](/manual/config/templates_out_of_the_box#template-upgrade) o template primeiro).
3. Se necessário, ajuste os valores dos macros do template.
4. Configure a instância monitorada para permitir o compartilhamento de dados com o Zabbix.

Uma descrição detalhada do template, incluindo a lista completa de macros, items e triggers, está disponível no arquivo README do template (acessível clicando no nome do template).

Os seguintes templates estão disponíveis:

-   [MSSQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mssql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MySQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Oracle por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PostgreSQL por ODBC](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_odbc/README.md?at=refs%2Fheads%2Frelease%2F7.0)

[comment]: # ({/29d0ee41-69d56449})
