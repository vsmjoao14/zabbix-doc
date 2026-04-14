[comment]: # ({705bbcfa-cb9df6d6})
# 7 Protocolo de exportação JSON delimitado por nova linha

Esta seção apresenta detalhes do protocolo de exportação no formato JSON delimitado por nova linha, usado em:

-   [exportação de dados para arquivos](/manual/config/export/files)
-   [streaming para sistemas externos](/manual/config/export/streaming)

Podem ser exportados:

-   [eventos de trigger](#trigger_events)
-   [valores de item](#item_values)
-   [tendências](#trends) (apenas exportação para arquivos)

Todos os arquivos têm a extensão .ndjson. Cada linha do arquivo de exportação é um objeto JSON.

[comment]: # ({/705bbcfa-cb9df6d6})

[comment]: # ({c21bdb3b-bc637674})
#### Eventos de trigger

As seguintes informações são exportadas para um evento de problema:

|Campo|<|<|Tipo|Descrição|
|-|-|----------|----------|------------------------------|
|*clock*|<|<|number|Número de segundos desde a Época até o momento em que o problema foi detectado (parte inteira).|
|*ns*|<|<|number|Número de nanossegundos a serem adicionados ao `clock` para obter o tempo preciso de detecção do problema.|
|*value*|<|<|number|1 (sempre).|
|*eventid*|<|<|number|ID do evento de problema.|
|*name*|<|<|string|Nome do evento de problema.|
|*severity*|<|<|number|Severidade do evento de problema (0 - Não classificado, 1 - Informação, 2 - Aviso, 3 - Médio, 4 - Alto, 5 - Desastre).|
|*hosts*|<|<|array|Lista de hosts envolvidos na expressão do trigger; deve haver pelo menos um elemento no array.|
| |\-|<|object|<|
|^| |*host*|string|Nome do host.|
|^|^|*name*|string|Nome visível do host.|
|*groups*|<|<|array|Lista de grupos de hosts de todos os hosts envolvidos na expressão do trigger; deve haver pelo menos um elemento no array.|
| |\-|<|string|Nome do grupo de hosts.|
|*tags*|<|<|array|Lista de tags de problema (pode estar vazia).|
| |\-|<|object|<|
|^| |*tag*|string|Nome da tag.|
|^|^|*value*|string|Valor da tag (pode estar vazio).|

As seguintes informações são exportadas para um evento de recuperação:

|Campo|Tipo|Descrição|
|--|--|------|
|*clock*|number|Número de segundos desde a Época até o momento em que o problema foi resolvido (parte inteira).|
|*ns*|number|Número de nanossegundos a serem adicionados ao `clock` para obter o tempo preciso de resolução do problema.|
|*value*|number|0 (sempre).|
|*eventid*|number|ID do evento de recuperação.|
|*p\_eventid*|number|ID do evento de problema.|

[comment]: # ({/c21bdb3b-bc637674})

[comment]: # ({9eccc413-9eccc413})
##### Exemplos

Problema:

    {"clock":1519304285,"ns":123456789,"value":1,"name":"O agente Zabbix está inacessível no Host B ou os pesquisadores estão muito ocupados no Zabbix Server","severity":3,"eventid ":42, "hosts":[{"host":"Host B", "name":"Host B visível"},{"host":"Servidor Zabbix","name":"Servidor Zabbix visível"} ],"groups":["Grupo X","Grupo Y","Grupo Z","Servidores Zabbix"],"tags":[{"tag":"disponibilidade","value":""}, {"tag":"data center","value":"Riga"}]}

Recuperação:

    {"clock":1519304345,"ns":987654321,"value":0,"eventid":43,"p_eventid":42}

Problema (geração de eventos de problemas múltiplos):

    {"clock":1519304286,"ns":123456789,"value":1,"eventid":43,"name":"O agente Zabbix está inacessível no Host B ou os pesquisadores estão muito ocupados no Zabbix Server","severity ":3,"hosts":[{"host":"Host B", "name":"Host B visível"},{"host":"Servidor Zabbix","name":"Servidor Zabbix visível"} ],"groups":["Grupo X","Grupo Y","Grupo Z","Servidores Zabbix"],"tags":[{"tag":"disponibilidade","value":""}, {"tag":"data center","value":"Riga"}]}

    {"clock":1519304286,"ns":123456789,"value":1,"eventid":43,"name":"O agente Zabbix está inacessível no Host B ou os pesquisadores estão muito ocupados no Zabbix Server","severity ":3,"hosts":[{"host":"Host B", "name":"Host B visível"},{"host":"Servidor Zabbix","name":"Servidor Zabbix visível"} ],"groups":["Grupo X","Grupo Y","Grupo Z","Servidores Zabbix"],"tags":[{"tag":"disponibilidade","value":""}, {"tag":"data center","value":"Riga"}]}

Recuperação:

    {"clock":1519304346,"ns":987654321,"value":0,"eventid":44,"p_eventid":43}

    {"clock":1519304346,"ns":987654321,"value":0,"eventid":44,"p_eventid":42}

[comment]: # ({/9eccc413-9eccc413})

[comment]: # ({3974e212-9faee484})
#### Valores de item

As seguintes informações são exportadas para um valor de item coletado:

|Campo|<|<|Tipo|Descrição|
|-|-|---------|---------|---------------------------|
|*host*|<|<|objeto|Nome do host do item.|
| |host|<|string|Nome do host.|
|^|name|<|string|Nome visível do host.|
|*groups*|<|<|array|Lista de grupos de hosts do host do item; deve haver pelo menos um elemento no array.|
| |\-|<|string|Nome do grupo de hosts.|
|*item_tags*|<|<|array|Lista de tags do item (pode estar vazia).|
| |\-|<|objeto|<|
|^| |*tag*|string|Nome da tag.|
|^|^|*value*|string|Valor da tag (pode estar vazio).|
|*itemid*|<|<|número|ID do item.|
|*name*|<|<|string|Nome visível do item.|
|*clock*|<|<|número|Número de segundos desde a Época até o momento em que o valor foi coletado (parte inteira).|
|*ns*|<|<|número|Número de nanossegundos a serem adicionados ao `clock` para obter o tempo preciso de coleta do valor.|
|*timestamp*<br>(*Log* apenas)|<|<|número|0 se não disponível.|
|*source*<br>(*Log* apenas)|<|<|string|String vazia se não disponível.|
|*severity*<br>(*Log* apenas)|<|<|número|0 se não disponível.|
|*eventid*<br>(*Log* apenas)|<|<|número|0 se não disponível.|
|*value*|<|<|número (para itens numéricos) ou<br>string (para itens de texto)|Valor do item coletado.|
|*type*|<|<|número|Tipo de valor coletado:<br>0 - numérico float, 1 - caractere, 2 - log, 3 - numérico sem sinal, 4 - texto, 5 - binário|

[comment]: # ({/3974e212-9faee484})

[comment]: # ({6353c75c-683a131b})
##### Exemplos

Valor numérico (sem sinal):

    {"host":{"host":"Host B","name":"Host B visible"},"groups":["Group X","Group Y","Group Z"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":3,"name":"Agent availability","clock":1519304285,"ns":123456789,"value":1,"type":3}

Valor numérico (float):

    {"host":{"host":"Host B","name":"Host B visible"},"groups":["Group X","Group Y","Group Z"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":4,"name":"CPU Load","clock":1519304285,"ns":123456789,"value":0.1,"type":0}

Valor de caractere, texto:

    {"host":{"host":"Host B","name":"Host B visible"},"groups":["Group X","Group Y","Group Z"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":2,"name":"Agent version","clock":1519304285,"ns":123456789,"value":"3.4.4","type":4}

Valor de log:

    {"host":{"host":"Host A","name":"Host A visible"},"groups":["Group X","Group Y","Group Z"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":1,"name":"Messages in log file","clock":1519304285,"ns":123456789,"timestamp":1519304285,"source":"","severity":0,"eventid":0,"value":"log file message","type":2}

[comment]: # ({/6353c75c-683a131b})

[comment]: # ({0fd6cef6-f534dda9})
#### Tendências

As seguintes informações são exportadas para um valor de tendência calculado:

|Campo|<|<|Tipo|Descrição|
|-|-|---------|---------|---------------------------|
|*host*|<|<|objeto|Nome do host do item.|
| |host|<|string|Nome do host.|
|^|name|<|string|Nome visível do host.|
|*groups*|<|<|array|Lista de grupos de hosts do host do item; deve haver pelo menos um elemento no array.|
| |\-|<|string|Nome do grupo de hosts.|
|*item_tags*|<|<|array|Lista de tags do item (pode estar vazia).|
| |\-|<|objeto|<|
|^| |*tag*|string|Nome da tag.|
|^|^|*value*|string|Valor da tag (pode estar vazio).|
|*itemid*|<|<|number|ID do item.|
|*name*|<|<|string|Nome visível do item.|
|*clock*|<|<|number|Número de segundos desde a Época até o momento em que o valor foi coletado (parte inteira).|
|*count*|<|<|number|Número de valores coletados para uma determinada hora.|
|*min*|<|<|number|Valor mínimo do item para uma determinada hora.|
|*avg*|<|<|number|Valor médio do item para uma determinada hora.|
|*max*|<|<|number|Valor máximo do item para uma determinada hora.|
|*type*|<|<|number|Tipo de valor:<br>0 - numérico float, 3 - numérico sem sinal|

[comment]: # ({/0fd6cef6-f534dda9})

[comment]: # ({dd3701c0-8606813d})
##### Exemplos

Valor numérico (sem sinal):

    {"host":{"host":"Host B","name":"Host B visible"},"groups":["Group X","Group Y","Group Z"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":3,"name":"Agent availability","clock":1519311600,"count":60,"min":1,"avg":1,"max":1,"type":3}

Valor numérico (float):

    {"host":{"host":"Host B","name":"Host B visible"},"groups":["Group X","Group Y","Group Z"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":4,"name":"CPU Load","clock":1519311600,"count":60,"min":0.01,"avg":0.15,"max":1.5,"type":0}

[comment]: # ({/dd3701c0-8606813d})
