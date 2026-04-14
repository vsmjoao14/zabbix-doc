[comment]: # (tags: snmp gateway)

[comment]: # ({6f013aad-20100ba3})
# 3 Gateway SNMP

[comment]: # ({/6f013aad-20100ba3})

[comment]: # ({8efbf69b-8cb5033f})
#### Visão geral

O Zabbix SNMP gateway é uma extensão AgentX para o snmpd que suporta polling e trapping SNMP.

Com o Zabbix SNMP gateway é possível usar o protocolo SNMP para recuperar:

-    dados de trigger;
-    dados de trigger de problema;
-    status do grupo de hosts (contagem de triggers por status de trigger por grupo)

Os dados são recuperados pelo OID, que é uma combinação de uma base comum e um sufixo específico. A **base** comum é definida no arquivo de configuração do SNMP gateway, por exemplo:

-    `BaseOID=1.3.6.1.4.1.3043.7.55` - para qualquer dado de trigger;
-    `ProblemBaseOID=1.3.6.1.4.1.3047.7.55` - para dados de trigger de problema;
-    `BaseOID=1.3.6.1.4.1.3046.7.55` - para status do grupo de hosts.

O **sufixo** do OID é definido na configuração dos triggers do host como uma **tag** (por exemplo, `OIDSuffix:3`) no frontend.

Neste caso, todas as informações para o trigger estarão disponíveis em `OID=1.3.6.1.4.1.3043.7.55.X.3`. "X" aqui será o número dos campos de dados do trigger (ou seja, 1 - sufixo, 2 - ID, 3 - expressão, 4 - descrição, etc.).

Para uma descrição mais detalhada e um exemplo de arquivo de configuração, consulte o [arquivo readme do SNMP gateway](https://git.zabbix.com/projects/ZT/repos/snmp-gateway/browse/README.md).

[comment]: # ({/8efbf69b-8cb5033f})

[comment]: # ({9b3e35c2-7863edd2})
#### Instalação e configuração

Consulte o arquivo [readme](https://git.zabbix.com/projects/ZT/repos/snmp-gateway/browse/README.md) do SNMP gateway para obter instruções sobre:

-    instalar e configurar o snmpd;
-    habilitar o suporte ao AgentX;
-    configurar o Zabbix SNMP gateway;
-    configurar traps SNMP para alterações de estado de trigger.

[comment]: # ({/9b3e35c2-7863edd2})

[comment]: # ({00cc632f-b9326041})
#### Recuperando dados

Com tudo configurado corretamente, você pode usar os comandos `snmpwalk` e `snmpget` para recuperar dados:

```
[user@localhost ~]# snmpget -v2c -c public 127.0.0.1 1.3.6.1.4.1.3043.7.55.2.3
SNMPv2-SMI::enterprises.3043.7.55.2.3 = INTEGER: 15247
```

```
[user@localhost ~]# snmpwalk -v2c -c public 127.0.0.1 1.3.6.1.4.1.3043.7.55
SNMPv2-SMI::enterprises.3043.7.55.1.1 = INTEGER: 1
SNMPv2-SMI::enterprises.3043.7.55.1.3 = INTEGER: 3
SNMPv2-SMI::enterprises.3043.7.55.1.4 = INTEGER: 4
SNMPv2-SMI::enterprises.3043.7.55.1.5 = INTEGER: 5
SNMPv2-SMI::enterprises.3043.7.55.1.6 = INTEGER: 6
SNMPv2-SMI::enterprises.3043.7.55.1.10 = INTEGER: 10
SNMPv2-SMI::enterprises.3043.7.55.2.1 = INTEGER: 15367
SNMPv2-SMI::enterprises.3043.7.55.2.3 = INTEGER: 15247
SNMPv2-SMI::enterprises.3043.7.55.2.4 = INTEGER: 15365
SNMPv2-SMI::enterprises.3043.7.55.2.5 = INTEGER: 15366
SNMPv2-SMI::enterprises.3043.7.55.2.6 = INTEGER: 13493
SNMPv2-SMI::enterprises.3043.7.55.2.10 = INTEGER: 13503
...
```

[comment]: # ({/00cc632f-b9326041})

[comment]: # ({3ac4c983-c8ec7b72})
##### Opções de filtragem

Você pode limitar as informações de trigger de problema na configuração do SNMP gateway:

-    por severidade (por padrão `ProblemMinSeverity=-1`)
-    ocultando problemas reconhecidos (por padrão `ProblemHideAck=false`)

Você pode limitar a contagem de problemas por grupo de host na configuração do SNMP gateway:

-    por triggers em estado desconhecido (por padrão `CountUnknown=false`)
-    por triggers com problemas reconhecidos/não reconhecidos/todos (por padrão `CountAcknowledgeStatus=all`)

[comment]: # ({/3ac4c983-c8ec7b72})
