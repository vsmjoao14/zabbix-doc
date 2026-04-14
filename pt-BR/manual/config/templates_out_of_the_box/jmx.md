[comment]: # ({19172a26-5ae18af3})
# 5 Operação do template JMX

Etapas para garantir a operação correta de templates que coletam métricas por [JMX](/manual/config/items/itemtypes/jmx_monitoring):

1. Certifique-se de que o [Java gateway](/manual/concepts/java#getting-java-gateway) do Zabbix está instalado e configurado corretamente.
2. [Vincule](/manual/config/templates/linking#linking-a-template) o template ao host de destino. O host deve ter a interface JMX configurada.<br>
Se o template não estiver disponível em sua instalação do Zabbix, talvez seja necessário [importar](/manual/config/templates_out_of_the_box#template-upgrade) o template primeiro.
3. Se necessário, ajuste os valores das macros do template.
4. Configure a instância monitorada para permitir o compartilhamento de dados com o Zabbix.

Uma descrição detalhada do template, incluindo a lista completa de macros, items e triggers, está disponível no arquivo README do template (acessível clicando no nome do template).

Os seguintes templates estão disponíveis:

-   [Apache ActiveMQ por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/activemq_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Apache Cassandra por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/cassandra_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Apache Kafka por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/kafka_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Apache Tomcat por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/tomcat_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [GridGain por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/gridgain_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Ignite por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/ignite_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [Jira Data Center por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/jira_datacenter_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [WildFly Domain por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/wildfly_domain_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)
-   [WildFly Server por JMX](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/app/wildfly_server_jmx/README.md?at=refs%2Fheads%2Frelease%2F7.0)

[comment]: # ({/19172a26-5ae18af3})
