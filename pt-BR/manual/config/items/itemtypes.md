[comment]: # ({06812ee1-06812ee1})
Tipos de Item

[comment]: # ({/06812ee1-06812ee1})

[comment]: # ({82607ffd-f03e2e9a})
#### Visão geral

Os tipos de item abrangem vários métodos de aquisição de dados do seu sistema.
Cada tipo de item possui seu próprio conjunto de chaves de item suportadas e
parâmetros obrigatórios.

Atualmente, os seguintes tipos de item são oferecidos pelo Zabbix:

-   [Verificações do agent Zabbix](/manual/config/items/itemtypes/zabbix_agent)
-   [Verificações do agent SNMP](/manual/config/items/itemtypes/snmp)
-   [Traps SNMP](/manual/config/items/itemtypes/snmptrap)
-   [Verificações IPMI](/manual/config/items/itemtypes/ipmi)
-   [Verificações simples](/manual/config/items/itemtypes/simple_checks)
    -   [Monitoramento VMware](/manual/vm_monitoring/vmware_keys)
-   [Monitoramento de arquivos de log](/manual/config/items/itemtypes/log_items)
-   [Itens calculados](/manual/config/items/itemtypes/calculated)
    -   [Cálculos agregados](/manual/config/items/itemtypes/calculated/aggregate)
-   [Verificações internas do Zabbix](/manual/config/items/itemtypes/internal)
-   [Verificações SSH](/manual/config/items/itemtypes/ssh_checks)
-   [Verificações Telnet](/manual/config/items/itemtypes/telnet_checks)
-   [Verificações externas](/manual/config/items/itemtypes/external)
-   [Itens trapper](/manual/config/items/itemtypes/trapper)
-   [Monitoramento JMX](/manual/config/items/itemtypes/jmx_monitoring)
-   [Verificações ODBC](/manual/config/items/itemtypes/odbc_checks)
-   [Itens dependentes](/manual/config/items/itemtypes/dependent_items)
-   [Verificações HTTP](/manual/config/items/itemtypes/http)
-   [Verificações Prometheus](/manual/config/items/itemtypes/prometheus)
-   [Itens de script](/manual/config/items/itemtypes/script)
-   [Itens de navegador](/manual/config/items/itemtypes/browser)

Detalhes para todos os tipos de item estão incluídos nas subpáginas desta seção.
Embora os tipos de item ofereçam muitas opções para coleta de dados,
existem opções adicionais por meio de [parâmetros de usuário](/manual/config/items/userparameters)
ou [módulos carregáveis](/manual/extensions/loadablemodules).

Algumas verificações são realizadas apenas pelo server Zabbix (como monitoramento sem agent), enquanto outras exigem o agent Zabbix ou até mesmo o Java gateway Zabbix (com monitoramento JMX).

::: noteimportant
Se um determinado tipo de item exigir uma [interface](/manual/config/hosts/host#configuration) específica (como uma verificação IPMI que precisa de uma interface IPMI no host), essa interface deve existir na definição do host.
:::

Várias interfaces podem ser definidas na definição do host: agent Zabbix,
agent SNMP, JMX e IPMI. Se um item puder usar mais de uma interface, ele
procurará as interfaces de host disponíveis (na ordem:
Agent→SNMP→JMX→IPMI) pela primeira apropriada para ser vinculada.

Todos os [itens](/manual/config/items/item#configuration) que retornam texto (caractere, log, tipos de informação de texto) também podem retornar apenas espaços em branco (quando aplicável), definindo o valor de retorno como uma string vazia (suportado desde a versão 2.0).

[comment]: # ({/82607ffd-f03e2e9a})
