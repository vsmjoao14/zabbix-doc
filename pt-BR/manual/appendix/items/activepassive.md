[comment]: # ({a6d31bd3-a6d31bd3})
# 2 Passive and active agent checks

[comment]: # ({/a6d31bd3-a6d31bd3})

[comment]: # ({1b7bc303-7bd0dd61})
#### Visão geral

Esta seção fornece detalhes sobre as verificações passivas e ativas realizadas pelo
[agent Zabbix](/manual/concepts/agent) e pelo [agent Zabbix 2](/manual/concepts/agent2).

O Zabbix usa um protocolo de comunicação baseado em JSON para se comunicar com
os agents.

Os protocolos do agent Zabbix e do agent Zabbix 2 foram unificados desde o Zabbix 7.0. A diferença entre as solicitações/respostas do agent Zabbix e do agent Zabbix 2 é expressa pelo valor da tag "variant".

[comment]: # ({/1b7bc303-7bd0dd61})

[comment]: # ({db675be2-e6db8dd6})
#### Checagens passivas

Uma checagem passiva é uma simples solicitação de dados. O server ou proxy do Zabbix solicita alguns dados (por exemplo, carga da CPU) e o agent do Zabbix envia o resultado de volta ao server.

As checagens passivas são executadas de forma assíncrona - não é necessário receber a resposta de uma solicitação antes que outras checagens sejam iniciadas. A resolução de DNS também é assíncrona.

O agent poller tentará se conectar a todos os endereços retornados pela consulta DNS. Isso garante que, se um endereço IP estiver inacessível, o poller tentará o próximo endereço disponível, aumentando a probabilidade de uma conexão bem-sucedida. Essa melhoria se aplica tanto ao server quanto ao proxy do Zabbix.

A concorrência máxima de checagens assíncronas é 1000 (definida por [MaxConcurrentChecksPerPoller](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller)).

O número de agent pollers assíncronos é definido pelo parâmetro [StartAgentPollers](/manual/appendix/config/zabbix_server#startagentpollers).

**Solicitação do server**

Para definição do cabeçalho e comprimento dos dados, consulte [detalhes do protocolo](/manual/appendix/protocols/header_datalen).

```json
{
  "request": "passive checks",
  "data": [
    {
      "key": "agent.version",
      "timeout": 3
    }
  ]
}
```

| Campo |<| Tipo | Obrigatório | Valor |
|-|------|--|-|-----------------------|
| request |<| _string_ | sim | `"passive checks"` |
| data |<| _array de objeto_ | sim | Item de checagem passiva. |
| | key | _string_ | sim | Chave do item com macros expandidas. |
|^| timeout | _number_ | sim | Tempo limite de comunicação. |

**Resposta do agent**

```json
{
  "version": "7.0.0",
  "variant": 2,
  "data": [
    {
      "value": "7.0.0"
    }
  ]
}
```

| Campo |<| Tipo | Obrigatório | Valor |
|-|------|--|-|-----------------------|
| version |<| _string_ | sim | O número da versão do agent. |
| variant |<| _number_ | sim | A variante do agent (*1* - Zabbix agent, *2* - Zabbix agent 2). |
| data |<| _array de objeto_ | sim |Contém o resultado da checagem. |
| | value | _string_ | não | O valor do item se a checagem foi bem-sucedida. |
| | error | _string_ | não | A mensagem de erro se a checagem não foi bem-sucedida. |

Por exemplo, para itens suportados:

1.  O server abre uma conexão TCP
2.  O server envia **<HEADER><DATALEN>{"request":"passive checks","data":[{"key":"agent.ping","timeout":3}]}**
3.  O agent lê a solicitação e responde com
    **<HEADER><DATALEN>{"version":"7.0.0","variant":2,"data":[{"value":1}]}**
4.  O server processa os dados para obter o valor, '1' neste caso
5.  A conexão TCP é fechada

Para itens não suportados:

1.  O server abre uma conexão TCP
2.  O server envia **<HEADER><DATALEN>{"request":"passive checks","data":[{"key":"vfs.fs.size\[/nono\]","timeout":3}]}**
3.  O agent lê a solicitação e responde com
    **<HEADER><DATALEN>{"version":"7.0.0","variant":2,"data":[{"error":"Unsupported item key."}]}**
4.  O server processa os dados, altera o estado do item para não suportado com a mensagem de erro especificada
5.  A conexão TCP é fechada

[comment]: # ({/db675be2-e6db8dd6})

[comment]: # ({8a5c8e4e-d33dfdd3})
##### Failover para o protocolo antigo

Para garantir que o Zabbix server ou proxy possa trabalhar com agents de versões anteriores à 7.0, que utilizam o protocolo em texto simples, foi implementado um failover para o protocolo antigo.

As verificações passivas são realizadas usando o protocolo JSON (7.0 e posteriores) após a reinicialização ou quando a configuração da interface é alterada.
Se nenhuma resposta JSON válida for recebida (o agent enviou "ZBX_NOTSUPPORTED"), o Zabbix irá armazenar em cache a interface como protocolo antigo e **tentar novamente** a verificação enviando apenas a chave do item.

Observe que a cada hora o Zabbix server/proxy tentará novamente trabalhar com o novo protocolo em todas as interfaces, retornando ao protocolo antigo se necessário.

[comment]: # ({/8a5c8e4e-d33dfdd3})

[comment]: # ({86593407-ecdd6e8e})
#### Checagens ativas

As checagens ativas requerem um processamento mais complexo.
O agent deve primeiro recuperar do server/proxy uma lista de items e/ou [comandos remotos](/manual/config/notifications/action/operation/remote_command) para processamento independente.

Os servers/proxies dos quais obter as checagens ativas são listados no parâmetro 'ServerActive' do [arquivo de configuração](/manual/appendix/config/zabbix_agent2) do agent.
A frequência de solicitação dessas checagens é definida pelo parâmetro 'RefreshActiveChecks' no mesmo arquivo de configuração.
No entanto, se a atualização das checagens ativas falhar, ela será tentada novamente após 60 segundos fixos.

[comment]: # ({/86593407-ecdd6e8e})

[comment]: # ({e520c471-4c14cd28})
::: notetip
Desde o Zabbix 6.4, o agent (em modo ativo) não recebe mais do server/proxy uma cópia completa da configuração a cada dois minutos (padrão).
Em vez disso, para diminuir o tráfego de rede e o uso de recursos, uma sincronização incremental da configuração é realizada a cada 5 segundos (padrão), na qual o server/proxy fornece uma cópia completa da configuração **apenas** se o agent ainda não a recebeu, ou se algo mudou na configuração do host, macros globais ou expressões regulares globais.
:::

[comment]: # ({/e520c471-4c14cd28})

[comment]: # ({63166bda-2f80420a})
O agent então periodicamente envia os novos valores para o(s) server(s).
Se o agent recebeu algum [comando remoto](/manual/config/notifications/action/operation/remote_command) para executar, o resultado da execução também será enviado.
Observe que a execução de comandos remotos em um agent ativo é suportada desde o Zabbix agent 7.0.

::: notetip
Se um agent estiver atrás do firewall, você pode considerar
usar apenas verificações ativas porque, nesse caso, não seria necessário
modificar o firewall para permitir conexões de entrada iniciais.
:::

[comment]: # ({/63166bda-2f80420a})

[comment]: # ({fa025abc-d898e135})
##### Obtendo a lista de items

**Requisição do agent**

A requisição de verificações ativas é usada para obter as verificações ativas a serem processadas pelo agent.
Esta requisição é enviada pelo agent ao iniciar e, em seguida, em intervalos definidos por [RefreshActiveChecks](/manual/appendix/config/zabbix_agent2).

```json
{
  "request": "active checks",
  "host": "Zabbix server",
  "host_metadata": "mysql,nginx",
  "interface": "zabbix.server.lan",
  "ip": "159.168.1.1",
  "port": 12050,
  "version": "7.0.0",
  "variant": 2,
  "config_revision": 1,
  "session": "e3dcbd9ace2c9694e1d7bbd030eeef6e"
}
```

| Campo | Tipo | Obrigatório | Valor |
|-|-|-|--------|
| request | _string_ | sim | `active checks` |
| host | _string_ | sim | Nome do host. |
| host_metadata | _string_ | não | O parâmetro de configuração HostMetadata ou o valor da métrica HostMetadataItem. |
| interface | _string_ | não | O parâmetro de configuração HostInterface ou o valor da métrica HostInterfaceItem. |
| ip | _string_ | não | O primeiro IP do parâmetro de configuração ListenIP, se definido. |
| port | _number_ | não | O valor do parâmetro de configuração ListenPort, se definido e não for a porta padrão de escuta do agent. |
| version | _string_ | sim | O número da versão do agent. |
| variant | _number_ | sim | A variante do agent (*1* - Zabbix agent, *2* - Zabbix agent 2). |
| config_revision | _number_ | não | Identificador de configuração para [sincronização incremental de configuração](#active-checks). |
| session | _string_ | não | Identificador de sessão para [sincronização incremental de configuração](#active-checks). |
  
**Resposta do server**

A resposta de verificações ativas é enviada pelo server de volta ao agent após processar a requisição de verificações ativas.
  
```json
{
  "response": "success",
  "config_revision": 2,
  "data": [
    {
      "key": "system.uptime",
      "itemid": 1234,
      "delay": "10s",
      "lastlogsize": 0,
      "mtime": 0
    },
    {
      "key": "agent.version",
      "itemid": 5678,
      "delay": "10m",
      "lastlogsize": 0,
      "mtime": 0,
      "timeout": "30s"
    }
  ],
  "commands": [
    {
      "command": "df -h --output=source,size / | awk 'NR>1 {print $2}'",
      "id": 1324,
      "wait": 1
    }
  ]
}

```

| Campo |<| Tipo | Obrigatório | Valor |
|-|------|--|-|-----------------------|
| response |<| _string_ | sim | `success` \| `failed` |
| info |<| _string_ | não | Informação de erro em caso de falha. |
| data |<| _array of objects_ | não | Items de verificação ativa. Omitido se a configuração do host não for alterada. |
| | key | _string_ | não | Chave do item com macros expandidas. |
|^| itemid | _number_ | não | Identificador do item. |
|^| delay | _string_ | não | Intervalo de atualização do item.<br>Intervalos flexíveis/agendados são suportados tanto pelo Zabbix agent quanto pelo Zabbix agent 2 desde o Zabbix 7.0. |
|^| lastlogsize | _number_ | não | lastlogsize do item. |
|^| mtime | _number_ | não | mtime do item. |
|^| timeout | _string_ | não | timeout do item. |
| refresh_unsupported |<| _number_ | não | Intervalo de atualização de item não suportado. |
| regexp |<| _array of objects_ | não | Expressões regulares globais. |
| | name | _string_ | não | Nome da expressão regular global. |
|^| expression | _string_ | não | Expressão regular global. |
|^| expression_type | _number_ | não | Tipo de expressão regular global. |
|^| exp_delimiter | _string_ | não | Delimitador de expressão regular global. |
|^| case_sensitive | _number_ | não | Configuração de sensibilidade a maiúsculas/minúsculas da expressão regular global. |
| commands |<| _array of objects_ | não | Comandos remotos a serem executados. Incluído se a execução de comando remoto foi acionada por uma [operação](/manual/config/notifications/action/operation#operations) de ação ou execução manual de [script](/manual/web_interface/frontend_sections/alerts/scripts). Observe que a execução de comando remoto em um agent ativo é suportada desde o Zabbix agent 7.0. Agents ativos mais antigos ignorarão quaisquer comandos remotos incluídos na resposta do server de verificações ativas. |
| | command | _string_ | não | Comando remoto. |
|^| id | _number_ | não | Identificador do comando remoto. |
|^| wait | _number_ | não | Modo de execução do comando remoto ("0" (nowait) para comandos de [operações](/manual/config/notifications/action/operation#operations) de ação; "1" (wait) para comandos de execução manual de [script](/manual/web_interface/frontend_sections/alerts/scripts)). |
|^| timeout | _number_ | não | Tempo limite de execução do comando remoto na configuração do [server](/manual/appendix/config/zabbix_server#timeout)/[proxy](/manual/appendix/config/zabbix_proxy#timeout). |
| config_revision | < | _number_ | não | Identificador de configuração para [sincronização incremental de configuração](#active-checks). Omitido se a configuração do host não for alterada. Incrementado se a configuração do host for alterada. |
  
O server deve responder com sucesso.

Por exemplo:

1.  O agent abre uma conexão TCP
2.  O agent solicita a lista de verificações
3.  O server responde com uma lista de items e comandos remotos a serem executados
4.  O agent analisa a resposta
5.  A conexão TCP é fechada
6.  O agent inicia a coleta periódica de dados e executa comandos remotos (suportado desde o Zabbix agent 7.0)

::: noteimportant
Observe que dados de configuração (sensíveis) podem
ficar disponíveis para partes que tenham acesso à porta trapper do Zabbix server
ao usar uma verificação ativa. Isso é possível porque qualquer pessoa pode
fingir ser um agent ativo e solicitar dados de configuração de item;
a autenticação não ocorre a menos que você use
as opções de [criptografia](/manual/encryption).
:::

[comment]: # ({/fa025abc-d898e135})

[comment]: # ({1e8860e1-8c5ecfe1})
##### Enviando dados coletados

**Agent envia**

A solicitação de dados do agent contém os valores dos items coletados e os valores dos comandos remotos executados (se houver).
  
```json
{
  "request": "agent data",
  "data": [
    {
      "id": 1,
      "itemid": 5678,
      "value": "7.0.0",
      "clock": 1712830783,
      "ns": 76808644
    },
    {
      "id": 2,
      "itemid": 1234,
      "value": "69672",
      "clock": 1712830783,
      "ns": 77053975
    }
  ],
  "commands": [
    {
      "id": 1324,
      "value": "16G"
    }
  ],
  "session": "8495cd52070e6ca52b371f29c8574165",
  "host": "Zabbix server",
  "version": "7.0.0",
  "variant": 2
}
```

| Campo |<| Tipo | Obrigatório | Valor |
|-|------|--|-|-----------------------|
| request |<| _string_ | sim | `agent data` |
| data |<| _array de objetos_ | sim | Valores dos items. |
| | id | _number_ | sim | O identificador do valor (contador incremental usado para verificar valores duplicados no caso de problemas de rede). |
|^| itemid | _number_ | sim | O identificador do item. |
|^| value | _string_ | não | O valor do item. |
|^| lastlogsize | _number_ | não | O lastlogsize do item. |
|^| mtime | _number_ | não | O mtime do item. |
|^| state | _number_ | não | O state do item. |
|^| source | _string_ | não | O source do log de eventos do valor. |
|^| eventid | _number_ | não | O eventid do log de eventos do valor. |
|^| severity | _number_ | não | O severity do log de eventos do valor. |
|^| timestamp | _number_ | não | O timestamp do log de eventos do valor. |
|^| clock | _number_ | sim | O timestamp do valor (segundos desde Epoch). |
|^| ns | _number_ | sim | O timestamp do valor em nanossegundos. |
| commands |<| _array de objetos_ | não | Resultado da execução de comandos remotos. Observe que a execução de comandos remotos em um agent ativo é suportada desde o Zabbix agent 7.0. Agents ativos mais antigos ignorarão quaisquer comandos remotos incluídos na resposta do servidor de verificações ativas. |
| | id | _number_ | não | Identificador do comando remoto. |
|^| value | _string_ | não | Resultado da execução do comando remoto se a execução foi bem-sucedida. |
|^| error | _string_ | não | Mensagem de erro da execução do comando remoto se a execução falhou. |
| session |<| _string_ | sim | Identificador de sessão exclusivo gerado cada vez que o agent é iniciado. |
| host |<| _string_ | sim | Nome do host. |
| version |<| _string_ | sim | O número da versão do agent. |
| variant |<| _number_ | sim | A variante do agent (*1* - Zabbix agent, *2* - Zabbix agent 2). |

Um ID virtual é atribuído a cada valor. O ID do valor é um contador
ascendente simples, exclusivo dentro de uma sessão de dados (identificada pelo token de sessão). Esse ID é usado para descartar valores duplicados que podem ser enviados em ambientes com conectividade ruim.

**Resposta do servidor**

A resposta de dados do agent é enviada pelo servidor de volta ao agent após o processamento da solicitação de dados do agent.
  
```json
{
  "response": "success",
  "info": "processed: 2; failed: 0; total: 2; seconds spent: 0.003534"
}
```

| Campo | Tipo | Obrigatório | Valor |
|-|-|-|--------|
| response | _string_ | sim | `success` \| `failed` |
| info | _string_ | sim | Resultados do processamento dos items. |
  
::: noteimportant
Se o envio de alguns valores falhar no servidor (por
exemplo, porque o host ou o item foi desabilitado ou excluído), o agent
não tentará reenviar esses valores.
:::

Por exemplo:

1.  O agent abre uma conexão TCP
2.  O agent envia uma lista de valores
3.  O servidor processa os dados e envia o status de volta
4.  A conexão TCP é fechada

::: noteimportant
A mensagem de erro será limitada a 2048 símbolos no lado do servidor.
:::

[comment]: # ({/1e8860e1-8c5ecfe1})

[comment]: # ({65122d4f-ee2b7a2a})
##### Mensagem de heartbeat

**Agent envia**

A mensagem de heartbeat é enviada por um agent ativo para o Zabbix server/proxy 
a cada HeartbeatFrequency segundos (configurado no arquivo de configuração do [Zabbix agent](/manual/appendix/config/zabbix_agentd)/
[agent 2](/manual/appendix/config/zabbix_agent2)).

Ela é usada para monitorar a disponibilidade de checagens ativas.

```json
{
  "request": "active check heartbeat",
  "host": "Zabbix server",
  "heartbeat_freq": 60,
  "version": "7.0.0",
  "variant": 2
}
```

| Campo | Tipo | Obrigatório | Valor |
|-|-|-|--------|
| request | _string_ | sim | `active check heartbeat` |
| host | _string_ | sim | O nome do host. |
| heartbeat_freq | _number_ | sim | A frequência de heartbeat do agent (parâmetro de configuração HeartbeatFrequency). |
| version | _string_ | sim | O número da versão do agent. |
| variant | _number_ | sim | A variante do agent (*1* - Zabbix agent, *2* - Zabbix agent 2). |

**Resposta de redirecionamento**

Quando um host foi reatribuído, o server pode instruir o agent a redirecionar seu heartbeat (e as checagens ativas subsequentes) para outro proxy ou instância de server.

```json
  {
    "response": "failed",
    "redirect": {
      "revision": 2,
      "address": "192.0.2.0:10055"
    }
  }
```

| Campo |<| Tipo | Obrigatório | Valor |
|-|------|--|-|-----------------------|
| response |<| _string_ | sim | `success` \| `failed` |
| redirect |<| _object_ | sim | Instruções de redirecionamento. |
| | revision | _number_ | sim | Identificador da revisão da configuração. |
|^| address | _string_ | sim | Endereço do server/proxy de destino. |

[comment]: # ({/65122d4f-ee2b7a2a})

[comment]: # ({e66043c4-e66043c4})
#### Protocolo XML antigo

::: noteclassic
O Zabbix irá tratar até 16 MB de dados XML codificados em
Base64, mas um único valor decodificado não poderá ser superior a 64 KB
ou será truncado para 64 KB durante a decodificação.
:::

#### Veja também

1.  [Mais detalhes sobre o protocolo do Zabbix Agent
    (inglês)](https://www.zabbix.org/wiki/Docs/protocols/zabbix_agent/3.0)

[comment]: # ({/e66043c4-e66043c4})
