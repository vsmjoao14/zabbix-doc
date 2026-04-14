[comment]: # ({b1624dc4-b1624dc4})
# 4 Usando macros em mensagens

[comment]: # ({/b1624dc4-b1624dc4})

[comment]: # ({807a440d-72998395})
#### Visão geral

Nos assuntos e textos das mensagens, você pode usar macros para um relatório de problemas mais eficiente.

Além de várias macros internas, [macros de usuário](/manual/config/macros/user_macros)
e [macros de expressão](/manual/config/macros/expression_macros) também são suportadas.
Uma [lista completa de macros](/manual/appendix/macros/supported_by_location) suportadas pelo Zabbix está disponível.

[comment]: # ({/807a440d-72998395})

[comment]: # ({e5ad63df-e5ad63df})
#### Exemplos

Exemplos aqui ilustram como você pode usar macros em mensagens.

[comment]: # ({/e5ad63df-e5ad63df})

[comment]: # ({ea278b25-102863de})
##### Exemplo 1

Assunto da mensagem:

    Problem: {TRIGGER.NAME}

Quando você receber a mensagem, o assunto da mensagem será substituído por algo como:

    Problem: Processor load is too high on Zabbix server

[comment]: # ({/ea278b25-102863de})

[comment]: # ({6cfc8714-1344257c})
##### Exemplo 2

Mensagem:

    Processor load is: {?last(/zabbix.zabbix.com/system.cpu.load[,avg1])}

Quando você receber a mensagem, a mensagem será substituída por algo como:

    Processor load is: 1.45

[comment]: # ({/6cfc8714-1344257c})

[comment]: # ({340cc8fc-3713b8a5})
##### Exemplo 3

Mensagem:

    Último valor: {?last(/{HOST.HOST}/{ITEM.KEY})}
    MÁX nos últimos 15 minutos: {?max(/{HOST.HOST}/{ITEM.KEY},15m)}
    MÍN nos últimos 15 minutos: {?min(/{HOST.HOST}/{ITEM.KEY},15m)}

Quando você receber a mensagem, ela será substituída por algo como:

    Último valor: 1.45
    MÁX nos últimos 15 minutos: 2.33
    MÍN nos últimos 15 minutos: 1.01

[comment]: # ({/340cc8fc-3713b8a5})

[comment]: # ({58ac40a2-88afe91c})
##### Exemplo 4

Mensagem:

    http://<server_ip_or_name>/zabbix/tr_events.php?triggerid={TRIGGER.ID}&eventid={EVENT.ID}

Quando você receber a mensagem, ela conterá um link para a página de *Detalhes do Evento*, que fornece informações sobre o evento, seu trigger e uma lista dos últimos eventos gerados pelo mesmo trigger.

[comment]: # ({/58ac40a2-88afe91c})

[comment]: # ({03494b42-d41797c6})
##### Exemplo 5

Informando sobre valores de vários hosts em uma expressão de trigger.

Mensagem:

    Nome do problema: {TRIGGER.NAME}
    Expressão do trigger: {TRIGGER.EXPRESSION}
     
    1. Valor do item em {HOST.NAME1}: {ITEM.VALUE1} ({ITEM.NAME1})
    2. Valor do item em {HOST.NAME2}: {ITEM.VALUE2} ({ITEM.NAME2})

Quando você receber a mensagem, a mensagem será substituída por algo como:

    Nome do problema: A carga do processador está muito alta em um host local
    Expressão do trigger: last(/Myhost/system.cpu.load[percpu,avg1])>5 or last(/Myotherhost/system.cpu.load[percpu,avg1])>5

    1. Valor do item em Myhost: 0.83 (Carga do processador (média de 1 min por núcleo))
    2. Valor do item em Myotherhost: 5.125 (Carga do processador (média de 1 min por núcleo))

[comment]: # ({/03494b42-d41797c6})

[comment]: # ({197676cf-0ee2664c})
##### Exemplo 6

Recebendo detalhes tanto do evento de problema quanto do evento de recuperação em uma mensagem de [recuperação](/manual/config/notifications/action/recovery_operations):

Mensagem:

    Problema:

    ID do evento: {EVENT.ID}
    Valor do evento: {EVENT.VALUE} 
    Status do evento: {EVENT.STATUS} 
    Hora do evento: {EVENT.TIME}
    Data do evento: {EVENT.DATE}
    Idade do evento: {EVENT.AGE}
    Reconhecimento do evento: {EVENT.ACK.STATUS} 
    Histórico de atualização do evento: {EVENT.UPDATE.HISTORY}

    Recuperação: 

    ID do evento: {EVENT.RECOVERY.ID}
    Valor do evento: {EVENT.RECOVERY.VALUE} 
    Status do evento: {EVENT.RECOVERY.STATUS} 
    Hora do evento: {EVENT.RECOVERY.TIME}
    Data do evento: {EVENT.RECOVERY.DATE}
    Dados operacionais: {EVENT.OPDATA}

Quando você receber a mensagem, as macros serão substituídas por algo como:

    Problema:

    ID do evento: 21874
    Valor do evento: 1 
    Status do evento: PROBLEM 
    Hora do evento: 13:04:30
    Data do evento: 2018.01.02
    Idade do evento: 5m 0s
    Reconhecimento do evento: Yes 
    Histórico de atualização do evento: 2018.01.02 13:05:51 "John Smith (Admin)"
    Ações: acknowledged.

    Recuperação: 

    ID do evento: 21896
    Valor do evento: 0 
    Status do evento: OK 
    Hora do evento: 13:10:07
    Data do evento: 2018.01.02
    Dados operacionais: Current value is 0.83

[comment]: # ({/197676cf-0ee2664c})
