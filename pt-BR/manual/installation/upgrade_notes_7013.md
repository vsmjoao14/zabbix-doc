[comment]: # ({797dcb36-e03ef403})
# 24 Notas de atualização para 7.0.13

[comment]: # ({/797dcb36-e03ef403})

[comment]: # ({e351bcdd-fdf1e4ea})
#### Resolução de macro secreta

Os valores das [macros de usuário secretas](/manual/config/macros/secret_macros) agora permanecerão mascarados nos [locais](/manual/config/macros/secret_macros#unmasked-locations) que suportam a resolução de macro secreta se forem referenciados indiretamente.
Por exemplo, as macros internas {ITEM.KEY}, {ITEM.KEY<1-9>}, {LLDRULE.KEY} usadas em tipos de mídia (parâmetros de Script ou Webhook) serão resolvidas para chaves de item contendo macros secretas mascaradas, como `net.tcp.port[******,******]` em vez de `net.tcp.port[192.0.2.0,80]`.

[comment]: # ({/e351bcdd-fdf1e4ea})

[comment]: # ({b83ccf6d-e6a5ac09})
#### Cálculo de disponibilidade da interface

O cálculo do status geral de disponibilidade da interface do host agora é afetado apenas por itens do tipo agent Zabbix, agent IPMI, agent JMX ou agent SNMP. Outros tipos de item que usam a interface, como verificações simples, não podem alterar o status da interface, portanto, agora estão excluídos do cálculo do status geral.

[comment]: # ({/b83ccf6d-e6a5ac09})
