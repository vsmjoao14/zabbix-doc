[comment]: # ({6b7e413a-7f0ac7a3})
# 2 Operação de template do Zabbix agent 2

Etapas para garantir a operação correta dos templates que coletam métricas com o [Zabbix agent 2](/manual/concepts/agent2):

1. Certifique-se de que o agent 2 está instalado no host e que a versão instalada contém o plugin necessário. Em alguns casos, pode ser necessário [atualizar](/manual/installation/upgrade) o agent 2 primeiro.
2. [Vincule](/manual/config/templates/linking#linking-a-template) o template ao host de destino (se o template não estiver disponível em sua instalação do Zabbix, talvez seja necessário [importar](/manual/config/templates_out_of_the_box#template-upgrade) o template primeiro).
3. Se necessário, ajuste os valores das macros do template. Observe que macros de usuário podem ser usadas para substituir parâmetros de configuração.
4. Configure a instância monitorada para permitir o compartilhamento de dados com o Zabbix.

::: noteimportant
Os templates do Zabbix agent 2 funcionam em conjunto com os plugins. Embora a configuração básica possa ser feita simplesmente ajustando macros de usuário, a personalização mais profunda pode ser alcançada [configurando o plugin](/manual/extensions/plugins#named_sessions) em si.
Por exemplo, se um plugin suportar sessões nomeadas, é possível monitorar várias entidades do mesmo tipo (por exemplo, MySQL1 e MySQL2) especificando uma sessão nomeada com seu próprio URI, nome de usuário e senha para cada entidade no arquivo de configuração.
:::

Uma descrição detalhada de um template, incluindo a lista completa de macros, items e triggers, está disponível no arquivo README do template (acessível clicando no nome do template).

Os seguintes templates estão disponíveis:

-   [Ceph por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/ceph_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Docker](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/docker/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Memcached](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/memcached/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MongoDB cluster por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mongodb_cluster/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MongoDB node por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mongodb/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MySQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [MySQL por Zabbix agent 2 ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Oracle por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/oracle_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PostgreSQL por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [PostgreSQL por Zabbix agent 2 ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/postgresql_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Redis](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/redis/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [SMART por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/server/smart_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [SMART por Zabbix agent 2 ativo](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/server/smart_agent2_active/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Systemd por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/systemd/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Certificado de website por Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/certificate_agent2/README.md?at=refs%2Fheads%2Frelease%2F7.0)

[comment]: # ({/6b7e413a-7f0ac7a3})
