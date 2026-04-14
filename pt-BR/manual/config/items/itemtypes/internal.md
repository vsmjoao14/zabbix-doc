[comment]: # attributes: notoc

[comment]: # ({8981e17d-8981e17d})
# 8 Verificações internas

[comment]: # ({/8981e17d-8981e17d})

[comment]: # ({3592298d-34928067})
#### Visão geral

As verificações internas permitem monitorar os processos internos do Zabbix.
Em outras palavras, você pode monitorar o que acontece com o Zabbix server ou o Zabbix proxy.

As verificações internas são calculadas:

-   no Zabbix server - se o host for monitorado pelo server
-   no Zabbix proxy - se o host for monitorado pelo proxy

As verificações internas são processadas pelo server ou proxy independentemente do status de manutenção do host.

Para usar este item, escolha o tipo de item **Zabbix internal**.

::: notetip
As verificações internas são processadas pelos pollers do Zabbix.
:::

[comment]: # ({/3592298d-34928067})

[comment]: # ({c3dbb6df-5d8f3b63})
#### Desempenho

O uso de alguns itens internos pode afetar negativamente o desempenho.
Esses itens são:

-   `zabbix[host,,items]`
-   `zabbix[host,,items_unsupported]`
-   `zabbix[hosts]`
-   `zabbix[items]`
-   `zabbix[items_unsupported]`
-   `zabbix[queue,,]`
-   `zabbix[requiredperformance]`
-   `zabbix[stats,,,queue,,]`
-   `zabbix[triggers]`

As seções do frontend [Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix) e [Fila](/manual/web_interface/frontend_sections/administration/queue) também são afetadas.

[comment]: # ({/c3dbb6df-5d8f3b63})

[comment]: # ({8a162bd9-74b446f4})
#### Checagens suportadas

As chaves de item são listadas sem parâmetros personalizáveis e informações adicionais.
Clique na chave do item para ver os detalhes completos.

|Chave do item|Descrição|
|--|--------|
|[zabbix\[boottime\]](#boottime)|O tempo de inicialização do processo do Zabbix server ou Zabbix proxy em segundos.|
|[zabbix\[cluster,discovery,nodes\]](#cluster.discovery)|Descobre os [nós do cluster de alta disponibilidade](/manual/concepts/server/ha).|
|[zabbix\[connector_queue\]](#connector.queue)|A contagem de valores enfileirados na fila do conector.|
|[zabbix\[discovery_queue\]](#discovery.queue)|A contagem de checagens de rede enfileiradas na fila de descoberta.|
|[zabbix\[host,,items\]](#host.items)|O número de items habilitados (suportados e não suportados) no host.|
|[zabbix\[host,,items_unsupported\]](#host.items.unsupported)|O número de items habilitados e não suportados no host.|
|[zabbix\[host,,maintenance\]](#maintenance)|O status de manutenção atual do host.|
|[zabbix\[host,active_agent,available\]](#active.available)|A disponibilidade das checagens de agent ativo no host.|
|[zabbix\[host,discovery,interfaces\]](#discovery.interfaces)|Os detalhes de todas as interfaces configuradas do host no frontend do Zabbix.|
|[zabbix\[host,,available\]](#host.available)|A disponibilidade da interface principal de um tipo específico de checagem no host.|
|[zabbix\[hosts\]](#hosts)|O número de hosts monitorados.|
|[zabbix\[items\]](#items)|O número de items habilitados (suportados e não suportados).|
|[zabbix\[items_unsupported\]](#items.unsupported)|O número de items não suportados.|
|[zabbix\[java,,\]](#java)|As informações sobre o Zabbix Java gateway.|
|[zabbix\[lld_queue\]](#lld.queue)|A contagem de valores enfileirados na fila de processamento de descoberta de baixo nível.|
|[zabbix\[preprocessing\]](#preprocessing)|Estatísticas dos valores recebidos pelo gerenciador de pré-processamento.|
|[zabbix\[preprocessing_queue\]](#preprocessing.queue)|A contagem de valores enfileirados na fila de pré-processamento.|
|[zabbix\[process,,,\]](#process)|A porcentagem de tempo que um processo específico do Zabbix ou um grupo de processos (identificados por \<type\> e \<mode\>) passou em \<state\>.|
|[zabbix\[proxy,,\]](#proxy)|As informações sobre o Zabbix proxy.|
|[zabbix\[proxy,discovery\]](#proxy.discovery)|A lista de proxies do Zabbix.|
|[zabbix\[proxy group,,available\]](#proxy.group.a)|O número de proxies online em um grupo de proxy.|
|[zabbix\[proxy group,,pavailable\]](#proxy.group.b)|A porcentagem de proxies online em um grupo de proxy.|
|[zabbix\[proxy group,,proxies\]](#proxy.group.c)|A lista de proxies do Zabbix em um grupo de proxy.|
|[zabbix\[proxy group,,state\]](#proxy.group.d)|O estado de um grupo de proxy.|
|[zabbix\[proxy group,discovery\]](#proxy.group.e)|Retorna uma lista de grupos de proxy com dados de configuração e dados em tempo real.|
|[zabbix\[proxy_buffer,buffer,\]](#proxy.buffer.mode)|Retorna as estatísticas de uso do buffer de memória do proxy.|
|[zabbix\[proxy_buffer,state,changes\]](#proxy.state.changes)|Retorna o número de mudanças de estado entre os modos de buffer disco/memória desde o início.|
|[zabbix\[proxy_buffer,state,current\]](#proxy.state.current)|Retorna o estado de trabalho atual onde os novos dados estão sendo armazenados.|
|[zabbix\[proxy_history\]](#proxy.history)|O número de valores na tabela de histórico do proxy aguardando para serem enviados ao server.|
|[zabbix\[queue,,\]](#queue)|O número de items monitorados na fila que estão atrasados pelo menos \<from\> segundos, mas menos de \<to\> segundos.|
|[zabbix\[rcache,,\]](#rcache)|As estatísticas de disponibilidade do cache de configuração do Zabbix.|
|[zabbix\[requiredperformance\]](#required.performance)|O desempenho necessário do Zabbix server ou Zabbix proxy, em novos valores por segundo esperados.|
|[zabbix\[stats,,\]](#stats)|Retorna as métricas internas de um Zabbix server ou proxy. Se \<ip\> e \<port\> forem especificados, as métricas são recuperadas da instância remota; caso contrário, da instância local.|
|[zabbix\[stats,,,queue,,\]](#stats.queue)|Retorna as métricas internas da fila de um Zabbix server ou proxy. Se \<ip\> e \<port\> forem especificados, as métricas são recuperadas da instância remota; caso contrário, da instância local.|
|[zabbix\[tcache,,\]](#tcache)|As estatísticas de efetividade do cache de função de tendência do Zabbix.|
|[zabbix\[triggers\]](#triggers)|O número de triggers habilitados no banco de dados do Zabbix, com todos os items habilitados em hosts habilitados.|
|[zabbix\[uptime\]](#uptime)|O tempo de atividade do processo do Zabbix server ou proxy em segundos.|
|[zabbix\[vcache,buffer,\]](#vcache)|As estatísticas de disponibilidade do cache de valores do Zabbix.|
|[zabbix\[vcache,cache,\]](#vcache.parameter)|As estatísticas de efetividade do cache de valores do Zabbix.|
|[zabbix\[version\]](#version)|A versão do Zabbix server ou proxy.|
|[zabbix\[vmware,buffer,\]](#vmware)|As estatísticas de disponibilidade do cache vmware do Zabbix.|
|[zabbix\[vps,written\]](#vps)|O número total de valores de histórico gravados no banco de dados.|
|[zabbix\[wcache,,\]](#wcache)|As estatísticas e disponibilidade do cache de escrita do Zabbix.|

[comment]: # ({/8a162bd9-74b446f4})

[comment]: # ({7ca89d39-0f6066ab})
#### Detalhes da chave do item

-   Parâmetros sem colchetes angulares são obrigatórios e devem ser usados *como estão* (por exemplo, "host" e "available" em `zabbix[host,<type>,available]`).
-   Parâmetros com colchetes angulares **<** **>** devem ser substituídos por um valor válido.
Se um parâmetro tiver um valor padrão, ele pode ser omitido.
-   Valores para itens e parâmetros de item rotulados como "não suportado em proxy" só podem ser recuperados se o host for monitorado pelo server.
Da mesma forma, valores "não suportados em server" só podem ser recuperados se o host for monitorado por proxy.

[comment]: # ({/7ca89d39-0f6066ab})

[comment]: # ({148a8a10-e52bbd1a})
##### zabbix[boottime] {#boottime}

<br>
O tempo de inicialização do processo do Zabbix server ou Zabbix proxy em segundos.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/148a8a10-e52bbd1a})

[comment]: # ({90f6506e-d1cde038})
##### zabbix[cluster,discovery,nodes] {#cluster.discovery}

<br>
Descobre os [nós do cluster de alta disponibilidade](/manual/concepts/server/ha).<br>
Valor de retorno: *objeto JSON*.

Comentários:

-   Este item pode ser usado em descoberta de baixo nível.
-   Os campos retornados correspondem principalmente às propriedades do [objeto de nó de alta disponibilidade](/manual/api/reference/hanode/object).
-   Campos adicionais:
    -   `db_timestamp` — hora atual do server (timestamp Unix) incluída na resposta
    -   `lastaccess_age` — segundos desde o último heartbeat do nó (db_timestamp - lastaccess)
    -   `status` — estado do nó:
        -   0 — standby
        -   1 — parado manualmente
        -   2 — indisponível
        -   3 — ativo

Exemplo de valores de retorno:

```json
[
  {
    "id": "ckvupihk70001z8mkpw5cg0u3",
    "name": "zabbix-prod-01",
    "status": 3,
    "address": "10.0.4.12:10051",
    "port": 10051,
    "lastaccess": 1756115995,
    "db_timestamp": 1756116000,
    "lastaccess_age": 5
  },
  {
    "id": "ckvx2a9k70004b1nq2hz9d7f",
    "name": "zabbix-standby-02",
    "status": 0,
    "address": "10.0.4.13:10051",
    "port": 10051,
    "lastaccess": 1756115550,
    "db_timestamp": 1756116000,
    "lastaccess_age": 450
  },
  {
    "id": "ckw0bq3l70007y4r1a0m5kz8",
    "name": "zabbix-backup-eu1",
    "status": 1,
    "address": "backup.example.com:10051",
    "port": 10051,
    "lastaccess": 1756105080,
    "db_timestamp": 1756116000,
    "lastaccess_age": 10920
  }
]
```

[comment]: # ({/90f6506e-d1cde038})

[comment]: # ({95827395-09c4f0cf})
##### zabbix[connector_queue] {#connector.queue}

<br>
A contagem de valores enfileirados na fila do conector.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/95827395-09c4f0cf})

[comment]: # ({15dcffea-fcd989ee})
##### zabbix[discovery_queue] {#discovery.queue}

<br>
A contagem de verificações de rede enfileiradas na fila de descoberta.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/15dcffea-fcd989ee})

[comment]: # ({099bfd88-f065c85f})
##### zabbix[host,,items] {#host.items}

<br>
O número de items habilitados (suportados e não suportados) no host.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/099bfd88-f065c85f})

[comment]: # ({4b7ee3b8-31a0bdcc})
##### zabbix[host,,items_unsupported] {#host.items.unsupported}

<br>
O número de items habilitados e não suportados no host.<br>
Valor de retorno: *Integer*.

[comment]: # ({/4b7ee3b8-31a0bdcc})

[comment]: # ({d1d26ce3-6220db31})
##### zabbix[host,,maintenance] {#maintenance}

<br>
O status de manutenção atual do host.<br>
Valores de retorno: *0* - estado normal; *1* - manutenção com coleta de dados; *2* - manutenção sem coleta de dados.

Comentários:

-   Este item é sempre processado pelo Zabbix server, independentemente da localização do host (no server ou proxy).
O proxy não receberá este item com os dados de configuração.
-   O segundo parâmetro deve estar vazio e é reservado para uso futuro.

[comment]: # ({/d1d26ce3-6220db31})

[comment]: # ({c0f07926-ec7187d4})
##### zabbix[host,active_agent,available] {#active.available}

<br>
A disponibilidade de verificações de agent ativo no host.<br>
Valores de retorno: *0* - desconhecido; *1* - disponível; *2* - não disponível.

[comment]: # ({/c0f07926-ec7187d4})

[comment]: # ({e96b325e-48ad1e26})
##### zabbix[host,discovery,interfaces] {#discovery.interfaces}

<br>
Os detalhes de todas as interfaces configuradas do host no frontend do Zabbix.<br>
Valor de retorno: *objeto JSON*.

Comentários:

-   Este item pode ser usado na [descoberta de baixo nível](/manual/discovery/low_level_discovery/examples/host_interfaces).
-   Este item não é suportado no proxy Zabbix.

[comment]: # ({/e96b325e-48ad1e26})

[comment]: # ({d6bd7987-9752a684})
##### zabbix[host,<type>,available] {#host.available}

<br>
A disponibilidade da interface principal de um determinado tipo de checagem no host.<br>
Valores de retorno: *0* - desconhecido; *1* - disponível; *2* - não disponível.

Parâmetros:

-   **type** - *agent*, *snmp*, *ipmi* ou *jmx*.

Comentários:

-   O valor do item é calculado de acordo com os parâmetros de configuração relacionados à [inacessibilidade/indisponibilidade](/manual/appendix/items/unreachability) do host.

[comment]: # ({/d6bd7987-9752a684})

[comment]: # ({e4039f9c-a65ef5bf})
##### zabbix[hosts] {#hosts}

<br>
O número de hosts monitorados.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/e4039f9c-a65ef5bf})

[comment]: # ({6cfb760d-f291ac50})
##### zabbix[items] {#items}

<br>
O número de items habilitados (suportados e não suportados).<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/6cfb760d-f291ac50})

[comment]: # ({241ba13b-53295b6d})
##### zabbix[items_unsupported] {#items.unsupported}

<br>
O número de items não suportados.<br>
Valor de retorno: *Integer*.

[comment]: # ({/241ba13b-53295b6d})

[comment]: # ({b7411e60-ba37fff4})
##### zabbix[java,,<param>] {#java}

<br>
A informação sobre o Zabbix Java gateway.<br>
Valores de retorno: *1* - se <param> for *ping*; *versão do Java gateway* - se <param> for *version* (por exemplo: "7.0.0").

Parâmetros:

-   **param** - *ping* ou *version*.

Comentários:

-   Este item pode ser usado para verificar a disponibilidade do Java gateway usando a função de trigger `nodata()`.
-   O segundo parâmetro deve estar vazio e é reservado para uso futuro.

[comment]: # ({/b7411e60-ba37fff4})

[comment]: # ({3a719da4-8f8235d6})
##### zabbix[lld_queue] {#lld.queue}

<br>
A contagem de valores enfileirados na fila de processamento de descoberta de baixo nível.<br>
Valor de retorno: *Integer*.

Comentários:

-   Este item pode ser usado para monitorar o comprimento da fila de processamento de descoberta de baixo nível.

[comment]: # ({/3a719da4-8f8235d6})

[comment]: # ({690c4b4a-b01e6c31})
##### zabbix[preprocessing] {#preprocessing}

<br>
Estatísticas dos valores recebidos pelo gerenciador de pré-processamento:

- *queued* - o número e o tamanho dos valores em fila que requerem pré-processamento (contador)
- *direct* - o número e o tamanho dos valores em fila que não requerem pré-processamento (contador)
- *queue* - a contagem de valores enfileirados na fila de pré-processamento (igual a `zabbix[preprocessing_queue]`)

Valor de retorno: *JSON*.

Este item é suportado desde o Zabbix 7.0.12.

Exemplo de valores de retorno:

```json
{"data":
    {
    "queued": {
        "count": 106,
        "size": 58620
    },
    "direct": {
        "count": 395,
        "size": 33843
    },
    "queue": 0
    }
}
```

[comment]: # ({/690c4b4a-b01e6c31})

[comment]: # ({cea1b6b0-3e07a93d})
##### zabbix[preprocessing_queue] {#preprocessing.queue}

<br>
A contagem de valores enfileirados na fila de pré-processamento.<br>
Valor de retorno: *Integer*.

Comentários:

-   Este item pode ser usado para monitorar o comprimento da fila de pré-processamento.

[comment]: # ({/cea1b6b0-3e07a93d})

[comment]: # ({6d42684e-b74b9537})
##### zabbix[process,<type>,<mode>,<state>] {#process}

<br>
A porcentagem de tempo que um processo Zabbix específico ou um grupo de processos (identificados por \<type\> e \<mode\>) passou em \<state\>.
É calculado apenas para o último minuto.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **type** - para [processos do server](/manual/concepts/server#server_process_types_and_threads): *agent poller*, *alert manager*, *alert syncer*, *alerter*, *availability manager*, *browser poller*, *configuration syncer*, *configuration syncer worker*, *connector manager*, *connector worker*, *discovery manager*, *discovery worker*, *escalator*, *ha manager* (*desde o Zabbix 7.0.5*), *history poller*, *history syncer*, *housekeeper*, *http agent poller*, *http poller*, *icmp pinger*, *internal poller*, *ipmi manager*, *ipmi poller*, *java poller*, *lld manager*, *lld worker*, *odbc poller*, *poller*, *preprocessing manager*, *preprocessing worker*, *proxy group manager*, *proxy poller*, *self-monitoring*, *service manager*, *snmp poller*, *snmp trapper*, *task manager*, *timer*, *trapper*, *trigger housekeeper*, *unreachable poller*, *vmware collector*;<br>para [processos do proxy](/manual/concepts/proxy#proxy_process_types_and_threads): *agent poller*, *availability manager*, *browser poller*, *configuration syncer*, *data sender*, *discovery manager*, *discovery worker*, *history syncer*, *housekeeper*, *http agent poller*, *http poller*, *icmp pinger*, *internal poller*, *ipmi manager*, *ipmi poller*, *java poller*, *odbc poller*, *poller*, *preprocessing manager*, *preprocessing worker*, *self-monitoring*, *snmp poller*, *snmp trapper*, *task manager*, *trapper*, *unreachable poller*, *vmware collector*;
-   **mode** - *avg* - valor médio para todos os processos de um determinado tipo (padrão);<br>*count* - retorna o número de forks para um determinado tipo de processo, <state> não deve ser especificado;<br>*max* - valor máximo;<br>*min* - valor mínimo;<br>*<process number>* - número do processo (entre 1 e o número de instâncias pré-forked; por exemplo, se 4 trappers estiverem em execução, o valor estará entre 1 e 4);
-   **state** - *busy* - o processo está em estado ocupado, por exemplo, processando uma solicitação (padrão);<br>*idle* - o processo está em estado ocioso, sem fazer nada.

Comentários:

-   Se \<mode\> for um número de processo Zabbix que não está em execução (por exemplo, com 5 pollers em execução, \<mode\> é especificado como 6), tal item se tornará não suportado.
-   Mínimo e máximo referem-se à porcentagem de uso para um único processo.
Portanto, se em um grupo de 3 pollers as porcentagens de uso por processo forem 2, 18 e 66, min retornará 2 e max retornará 66.
-   Os processos relatam o que estão fazendo na memória compartilhada e o processo de auto-monitoramento resume esses dados a cada segundo.
Mudanças de estado (busy/idle) são registradas na mudança - assim, um processo que se torna ocupado é registrado como tal e não muda ou atualiza o estado até que se torne ocioso.
Isso garante que mesmo processos totalmente travados sejam corretamente registrados como 100% ocupados.
-   Atualmente, "busy" significa "não dormindo", mas no futuro estados adicionais podem ser introduzidos - aguardando locks, realizando consultas ao banco de dados, etc.
Observe que, desde o Zabbix 7.0.6, os pollers assíncronos são considerados ocupados se atingirem o limite definido pelo parâmetro de configuração MaxConcurrentChecksPerPoller do [server](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller)/[proxy](/manual/appendix/config/zabbix_proxy#maxconcurrentchecksperpoller).
-   No Linux e na maioria dos outros sistemas, a resolução é de 1/100 de segundo.

Exemplos:

```default
zabbix[process,poller,avg,busy] #tempo médio dos processos poller fazendo algo durante o último minuto
zabbix[process,"icmp pinger",max,busy] #tempo máximo gasto fazendo algo por qualquer processo ICMP pinger durante o último minuto
zabbix[process,"history syncer",2,busy] #tempo gasto fazendo algo pelo history syncer número 2 durante o último minuto
zabbix[process,trapper,count] #quantidade de processos trapper atualmente em execução
```

[comment]: # ({/6d42684e-b74b9537})

[comment]: # ({c6987812-d90bc125})
##### zabbix[proxy,<name>,<param>] {#proxy}

<br>
Informação sobre o proxy Zabbix.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **name** - o nome do proxy;
-   **param** - *lastaccess* - o timestamp da última mensagem de heartbeat recebida do proxy;<br>*delay* - quanto tempo os valores coletados não foram enviados; calculado como "proxy delay" + ("current server time" - "proxy lastaccess"), onde "proxy delay" é a diferença entre o tempo atual do proxy e o timestamp do valor não enviado mais antigo no proxy.

Comentários:

-   Este item é sempre processado pelo Zabbix server, independentemente da localização do host (no server ou proxy).
-   A função [`fuzzytime()`](/manual/appendix/functions/history#fuzzytime) pode ser usada para verificar a disponibilidade do proxy.

Exemplo:

```default
zabbix[proxy,"Germany",lastaccess] #o timestamp da última mensagem de heartbeat recebida do proxy "Germany"
```

[comment]: # ({/c6987812-d90bc125})

[comment]: # ({32bb15b6-fd9ea3f4})
##### zabbix[proxy,discovery] {#proxy.discovery}

<br>
A lista de proxies Zabbix com nome, modo, criptografia, compressão, versão, última vez visto, contagem de hosts, contagem de items, valores necessários por segundo (vps), status da versão (atual/desatualizado/não suportado), timeouts por tipo de item, nome do grupo do proxy (se o proxy pertence a um grupo), estado (desconhecido/offline/online).<br>
Valor de retorno: *objeto JSON*.

[comment]: # ({/32bb15b6-fd9ea3f4})

[comment]: # ({64d10731-128da6e4})
##### zabbix[proxy group,<name>,available] {#proxy.group.a}

<br>
O número de proxies online em um grupo de proxies.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **name** - o nome do grupo de proxies.

[comment]: # ({/64d10731-128da6e4})

[comment]: # ({b98b7e02-f6409765})
##### zabbix[proxy group,<name>,pavailable] {#proxy.group.b}

<br>
A porcentagem de proxies online em um grupo de proxies.<br>
Valor de retorno: *Float*.

Parâmetros:

-   **name** - o nome do grupo de proxies.

[comment]: # ({/b98b7e02-f6409765})

[comment]: # ({2d33356a-eb80ae15})
##### zabbix[proxy group,<name>,proxies] {#proxy.group.c}

<br>
A lista de proxies Zabbix em um grupo de proxies com nome, modo, criptografia, compactação, versão, última visualização, contagem de hosts, contagem de items, valores necessários por segundo (vps), status da versão (atual/desatualizada/não suportada), timeouts, nome do grupo de proxies, estado (desconhecido/offline/online).<br>
Valor de retorno: *JSON*.

Parâmetros:

-   **name** - o nome do grupo de proxies.

[comment]: # ({/2d33356a-eb80ae15})

[comment]: # ({ae123401-5e626558})
##### zabbix[proxy group,<name>,state] {#proxy.group.d}

<br>
O estado de um grupo de proxy.<br>
Valor de retorno: *0* - desconhecido; *1* - offline; *2* - recuperando; *3* - online; *4* - degradando.

Parâmetros:

-   **name** - o nome do grupo de proxy.

[comment]: # ({/ae123401-5e626558})

[comment]: # ({b7aaf303-74a77de1})
##### zabbix[proxy group,discovery] {#proxy.group.e}

<br>
Retorna uma lista de grupos de proxy com dados de configuração e dados em tempo real.
Os dados de configuração incluem o nome do grupo de proxy, o atraso de failover e o número mínimo de proxies online necessários.
Os dados em tempo real incluem o estado do grupo de proxy (veja os comentários para detalhes), o número de proxies online e a porcentagem de proxies online.<br>
Valor de retorno: *JSON*.

Comentários:

-    Este item não retorna proxies sem grupo.
-    Se houver um valor inválido para "failover_delay" ou "min_online", então um valor especial *-1* é relatado para indicar isso.
Valores inválidos podem ocorrer se macros forem usadas para configuração e as macros não puderem ser expandidas para um valor válido.
-    O estado do grupo de proxy é relatado como um inteiro: *0* - desconhecido; *1* - offline; *2* - recuperando; *3* - online; *4* - degradando.

Exemplo de valores de retorno:

```json
{
    "groups": [
       { "name": "Riga", "failover_delay": 60, "min_online": 1 },
       { "name": "Tokyo", "failover_delay": 60, "min_online": 2 },
       { "name": "Porto Alegre", "failover_delay": 60, "min_online": 3 }
    ],
    "details": {
        "Riga": { "state": 3, "available": 10, "pavailable": 20 },
        "Tokyo": { "state": 3, "available": 10, "pavailable": 20 },
        "Porto Alegre": { "state": 1, "available": 0, "pavailable": 0 }
    }
}
```

[comment]: # ({/b7aaf303-74a77de1})

[comment]: # ({96175ec3-3cbda156})
##### zabbix[proxy_buffer,buffer,<mode>] {#proxy.buffer.mode}

<br>
As estatísticas de uso do buffer de memória do proxy.<br>
Valores de retorno: *Integer* (para tamanho); *Float* (para porcentagem).

Parâmetros:

-   **mode**: *total* - o tamanho total do buffer (pode ser usado para verificar se o buffer de memória está habilitado);<br>*free* - o tamanho do buffer livre;<br>*pfree* - a porcentagem do buffer livre;<br>*used* - o tamanho do buffer usado;<br>*pused* - a porcentagem do buffer usado.

Comentários:

-   Retorna um erro 'Proxy memory buffer is disabled' quando o buffer de memória está desabilitado;<br>
-   Este item não é suportado no Zabbix server.

[comment]: # ({/96175ec3-3cbda156})

[comment]: # ({c82bd137-2cf98704})
##### zabbix[proxy_buffer,state,changes] {#proxy.state.changes}

<br>
Retorna o número de mudanças de estado entre os modos de buffer de disco/memória desde o início.<br>
Valores de retorno: *Inteiro*; *0* - o buffer de memória está desabilitado.

Comentários:

-   Mudanças frequentes de estado indicam que o tamanho ou a idade do buffer de memória devem ser aumentados.
-   Se o estado do buffer de memória for monitorado com pouca frequência (por exemplo, uma vez por minuto), o buffer pode alternar seu estado sem que isso seja registrado.

[comment]: # ({/c82bd137-2cf98704})

[comment]: # ({911749cd-c72fc132})
##### zabbix[proxy_buffer,state,current] {#proxy.state.current}

<br>
Retorna o estado de trabalho atual onde os novos dados estão sendo armazenados.<br>
Valores de retorno: *0* - disco; *1* - memória.

Comentários:

-   "0" também é retornado quando o buffer de memória está desabilitado.

[comment]: # ({/911749cd-c72fc132})

[comment]: # ({5e74b0db-5b463b30})
##### zabbix[proxy_history] {#proxy.history}

<br>
O número de valores na tabela de histórico do proxy aguardando para serem enviados ao server.<br>
Valores de retorno: *Inteiro*.

Comentários:

-   Este item não é suportado no Zabbix server.

[comment]: # ({/5e74b0db-5b463b30})

[comment]: # ({60c8e55e-ebe20dec})
##### zabbix[queue,<from>,<to>] {#queue}

<br>
O número de items monitorados na fila que estão atrasados pelo menos \<from\> segundos, mas menos de \<to\> segundos.<br>
Valor de retorno: *Integer*.

Parâmetros:

-   **from** - atrasado por pelo menos (o padrão é 6 segundos);
-   **to** - atrasado por no máximo (o padrão é infinito).

Comentários:

-   [Sufixos de tempo](/manual/appendix/suffixes) (s,m,h,d,w) são suportados nos parâmetros.

::: noteimportant
O Zabbix proxy não tem conhecimento dos períodos de manutenção; veja [Cálculo de filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para detalhes.
:::

[comment]: # ({/60c8e55e-ebe20dec})

[comment]: # ({f4422d28-04aafd0c})
##### zabbix[rcache,<cache>,<mode>] {#rcache}

<br>
As estatísticas de disponibilidade do cache de configuração do Zabbix.<br>
Valores de retorno: *Integer* (para tamanho); *Float* (para porcentagem).

Parâmetros:

-   **cache** - *buffer*;
-   **mode** - *total* - o tamanho total do buffer;<br>*free* - o tamanho do buffer livre;<br>*pfree* - a porcentagem do buffer livre;<br>*used* - o tamanho do buffer usado;<br>*pused* - a porcentagem do buffer usado.

[comment]: # ({/f4422d28-04aafd0c})

[comment]: # ({2b0828e0-f2b37a90})
##### zabbix[requiredperformance] {#required.performance}

<br>
O desempenho necessário do Zabbix server ou Zabbix proxy, em novos valores por segundo esperados.<br>
Valor de retorno: *Float*.

Comentários:

-   Correlaciona-se aproximadamente com "Desempenho necessário do server, novos valores por segundo" em *Relatórios > [Informações do sistema](/manual/web_interface/frontend_sections/reports/status_of_zabbix)*.

[comment]: # ({/2b0828e0-f2b37a90})

[comment]: # ({f3f836d6-8054c8ab})
##### zabbix[stats,<ip>,<port>] {#stats}

<br>
Retorna as métricas internas de um Zabbix server ou proxy. Se \<ip\> e \<port\> forem especificados, as métricas são recuperadas da instância remota; caso contrário, da instância local.<br>
Valores de retorno: *objeto JSON*.

Parâmetros:

-   **ip** - a lista de IP/DNS/máscara de rede dos servers/proxies a serem consultados remotamente (o padrão é 127.0.0.1);
-   **port** - a porta do server/proxy a ser consultado remotamente (o padrão é 10051).

Comentários:

-   A solicitação de stats só será aceita dos endereços listados no parâmetro 'StatsAllowedIP' do [server](/manual/appendix/config/zabbix_server)/[proxy](/manual/appendix/config/zabbix_proxy) na instância de destino.
-   Um conjunto selecionado de métricas internas é retornado por este item.
Para detalhes, consulte [Monitoramento remoto de estatísticas do Zabbix](/manual/appendix/items/remote_stats#exposed_metrics).

[comment]: # ({/f3f836d6-8054c8ab})

[comment]: # ({ed54c3d1-d7c2c9be})
##### zabbix[stats,<ip>,<port>,queue,<from>,<to>] {#stats.queue}

<br>
Retorna as métricas internas da fila (veja `zabbix[queue,<from>,<to>]`) de um Zabbix server ou proxy. Se \<ip\> e \<port\> forem especificados, as métricas são obtidas da instância remota; caso contrário, da instância local.<br>
Valores de retorno: *objeto JSON*.

Parâmetros:

-   **ip** - a lista de IP/DNS/máscara de rede dos servers/proxies a serem consultados remotamente (o padrão é 127.0.0.1);
-   **port** - a porta do server/proxy a ser consultado remotamente (o padrão é 10051);
-   **from** - atrasado por pelo menos (o padrão é 6 segundos);
-   **to** - atrasado por no máximo (o padrão é infinito).

Comentários:

-   A solicitação de estatísticas só será aceita dos endereços listados no parâmetro 'StatsAllowedIP' do [server](/manual/appendix/config/zabbix_server)/[proxy](/manual/appendix/config/zabbix_proxy) na instância de destino.
-   Um conjunto selecionado de métricas internas é retornado por este item.
Para detalhes, veja [Monitoramento remoto das estatísticas do Zabbix](/manual/appendix/items/remote_stats#exposed_metrics).

::: noteimportant
O Zabbix proxy não tem conhecimento dos períodos de manutenção; veja [Cálculo das filas durante a manutenção](/manual/maintenance#calculation-of-queues-during-maintenance) para detalhes.
:::

[comment]: # ({/ed54c3d1-d7c2c9be})

[comment]: # ({6176cbcb-c688d590})
##### zabbix[tcache,cache,<parameter>] {#tcache}

<br>
As estatísticas de eficácia do cache de função de tendência do Zabbix.<br>
Valores de retorno: *Integer* (para tamanho); *Float* (para porcentagem).

Parâmetros:

-   **parameter** - *all* - solicitações totais de cache (padrão);<br>*hits* - acertos de cache;<br>*phits* - porcentagem de acertos de cache;<br>*misses* - falhas de cache;<br>*pmisses* - porcentagem de falhas de cache;<br>*items* - o número de items em cache;<br>*requests* - o número de solicitações em cache;<br>*pitems* - porcentagem de items em cache de items em cache + solicitações.
Uma porcentagem baixa provavelmente significa que o tamanho do cache pode ser reduzido.

Comentários:

-   Este item não é suportado no proxy Zabbix.

[comment]: # ({/6176cbcb-c688d590})

[comment]: # ({5ed7a34c-9699e4ca})
##### zabbix[triggers] {#triggers}

<br>
O número de triggers habilitados no banco de dados do Zabbix, com todos os items habilitados em hosts habilitados.<br>
Valor de retorno: *Inteiro*.

Comentários:

-   Este item não é suportado no proxy Zabbix.

[comment]: # ({/5ed7a34c-9699e4ca})

[comment]: # ({3883a5b8-a5c8cdec})
##### zabbix[uptime] {#uptime}

<br>
O tempo de atividade do processo do Zabbix server ou proxy em segundos.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/3883a5b8-a5c8cdec})

[comment]: # ({84585ed2-304cb09c})
##### zabbix[vcache,buffer,<mode>] {#vcache}

<br>
As estatísticas de disponibilidade do cache de valores do Zabbix.<br>
Valores de retorno: *Integer* (para tamanho); *Float* (para porcentagem).

Parâmetros:

-   **mode** - *total* - o tamanho total do buffer;<br>*free* - o tamanho do buffer livre;<br>*pfree* - a porcentagem do buffer livre;<br>*used* - o tamanho do buffer usado;<br>*pused* - a porcentagem do buffer usado.

Comentários:

-   Este item não é suportado no proxy Zabbix.

[comment]: # ({/84585ed2-304cb09c})

[comment]: # ({e8f4addd-1454b994})
##### zabbix[vcache,cache,<parameter>] {#vcache.parameter}

<br>
As estatísticas de eficácia do cache de valores do Zabbix.<br>
Valor de retorno: *Integer*.
Se <parameter> for definido como *mode*, o valor de retorno será: *0* - modo normal; *1* - modo de pouca memória.

Parâmetros:

-   **parameter** - *requests* - o número total de solicitações;<br>*hits* - o número de acertos no cache (valores históricos obtidos do cache);<br>*misses* - o número de falhas no cache (valores históricos obtidos do banco de dados);<br>*mode* - o modo de operação do cache de valores.

Comentários:

-   Uma vez que o modo de pouca memória tenha sido ativado, o cache de valores permanecerá nesse estado por 24 horas, mesmo que o problema que acionou esse modo seja resolvido antes.
-   Você pode usar essa chave com a etapa de pré-processamento *Change per second* para obter estatísticas de valores por segundo.
-   Este item não é suportado no Zabbix proxy.

[comment]: # ({/e8f4addd-1454b994})

[comment]: # ({ac821e48-ddde46a0})
##### zabbix[version] {#version}

<br>
A versão do Zabbix server ou proxy.<br>
Valor de retorno: *String*.
Por exemplo: `7.0.0`.

[comment]: # ({/ac821e48-ddde46a0})

[comment]: # ({aae81fd0-dda0c008})
##### zabbix[vmware,buffer,<mode>] {#vmware}

<br>
As estatísticas de disponibilidade do cache vmware do Zabbix.<br>
Valores de retorno: *Integer* (para tamanho); *Float* (para porcentagem).

Parâmetros:

-   **mode** - *total* - o tamanho total do buffer;<br>*free* - o tamanho do buffer livre;<br>*pfree* - a porcentagem do buffer livre;<br>*used* - o tamanho do buffer usado;<br>*pused* - a porcentagem do buffer usado.

[comment]: # ({/aae81fd0-dda0c008})

[comment]: # ({510ec9a7-39aec89e})
##### zabbix[vps,written] {#vps}

<br>
O número total de valores históricos gravados no banco de dados.<br>
Valor de retorno: *Inteiro*.

[comment]: # ({/510ec9a7-39aec89e})

[comment]: # ({7d2a4e4a-9fa76fcd})
##### zabbix[wcache,<cache>,<mode>] {#wcache}

<br>
As estatísticas e disponibilidade do cache de gravação do Zabbix.<br>
Valores de retorno: *Integer* (para número/tamanho); *Float* (para porcentagem).

Parâmetros:

-   **cache** - *values*, *history*, *index* ou *trend*;
-   **mode** - (com *values*) *all* (padrão) - o número total de valores processados pelo Zabbix server/proxy, exceto itens não suportados (contador);<br>*float* - o número de valores float processados (contador);<br>*uint* - o número de valores inteiros sem sinal processados (contador);<br>*str* - o número de valores de caracteres/string processados (contador);<br>*log* - o número de valores de log processados (contador);<br>*text* - o número de valores de texto processados (contador);<br>*bin* - o número de valores binários processados (contador);<br>*not supported* - o número de vezes que o processamento do item resultou em item tornando-se não suportado ou permanecendo nesse estado (contador);<br>(com *history*, *index*, *trend* cache) *pfree* (padrão) - a porcentagem de buffer livre;<br>*total* - o tamanho total do buffer;<br>*free* - o tamanho do buffer livre;<br>*used* - o tamanho do buffer usado;<br>*pused* - a porcentagem do buffer usado.

Comentários:

-   O parâmetro de cache `trend` não é suportado com o Zabbix proxy.
-   O cache de histórico é usado para armazenar valores de item.
Um número baixo indica problemas de desempenho no lado do banco de dados.
-   O cache de índice de histórico é usado para indexar os valores armazenados no cache de histórico.
-   Após o cache de histórico ser preenchido e então limpo, o cache de índice de histórico ainda manterá alguns dados.
Esse comportamento é esperado e ajuda o sistema a funcionar de forma mais eficiente, evitando o processamento extra necessário para redimensionar constantemente a memória.
-   O cache de tendência armazena o agregado para a hora atual para todos os itens que recebem dados.
-   Você pode usar a chave zabbix[wcache,values] com a etapa de pré-processamento *Change per second* para obter estatísticas de valores por segundo.

[comment]: # ({/7d2a4e4a-9fa76fcd})
