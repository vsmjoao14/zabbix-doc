[comment]: # ({9f1711bf-9f1711bf})
# 16 Monitoração distribuída

[comment]: # ({/9f1711bf-9f1711bf})

[comment]: # ({e207d054-e207d054})
#### Visão geral

O Zabbix fornece uma maneira eficaz e confiável de monitorar uma infraestrutura de TI distribuída usando Zabbix
[proxies](/manual/distributed_monitoring/proxies).

Os proxies podem ser usados para coletar dados localmente em nome de um Zabbix server centralizado e, em seguida, reportar os dados ao server.

[comment]: # ({/e207d054-e207d054})

[comment]: # ({8305d7b3-6744cab9})
##### Recursos do proxy

Ao decidir usar ou não um proxy, várias considerações devem ser levadas em conta.

| |Proxy|
|--------|--|
|*Leve*|**Sim**|
|*GUI*|Não|
|*Funciona independentemente*|**Sim**|
|*Fácil manutenção*|**Sim**|
|*Criação automática de banco de dados*|**Sim**^1^|
|*Administração local*|Não|
|*Pronto para hardware embarcado*|**Sim**|
|*Conexões TCP unidirecionais*|**Sim**|
|*Configuração centralizada*|**Sim**|
|*Gera notificações*|Não|

^1^ O recurso de criação automática de banco de dados funciona apenas com SQLite.
Outros bancos de dados suportados requerem [configuração manual](/manual/appendix/install/db_scripts).

::: noteimportant
O proxy Zabbix não reconhece períodos de manutenção; veja [Cálculo de filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para mais detalhes.
:::

[comment]: # ({/8305d7b3-6744cab9})
