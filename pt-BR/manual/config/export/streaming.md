[comment]: # ({cdb0d4ea-b45624e8})
# 2 Transmitindo para sistemas externos

[comment]: # ({/cdb0d4ea-b45624e8})

[comment]: # ({bb58a629-c479d2fd})
#### Visão geral

É possível transmitir valores de item e eventos do Zabbix para sistemas externos via HTTP (veja [detalhes do protocolo](#protocol)).

O filtro de tags pode ser usado para transmitir subconjuntos de valores de item ou eventos.

Dois processos do Zabbix server são responsáveis pelo streaming de dados: `connector manager` e `connector worker`.
Um item interno do Zabbix `zabbix[connector_queue]` permite monitorar a contagem de valores enfileirados na fila do conector.

[comment]: # ({/bb58a629-c479d2fd})

[comment]: # ({c58b149e-cfad3c2f})
#### Configuração

As seguintes etapas são necessárias para configurar o streaming de dados para um sistema externo:

1\. Tenha um sistema remoto configurado para receber dados do Zabbix.
Para este propósito, as seguintes ferramentas estão disponíveis:

-   Um exemplo de [receiver](https://git.zabbix.com/projects/ZT/repos/receiver/browse) simples que registra as informações recebidas nos arquivos `events.ndjson` e `history.ndjson`.
-   [Conector Kafka para o Zabbix server](https://git.zabbix.com/projects/ZT/repos/kafka-connector/browse) - um servidor leve escrito em Go, projetado para encaminhar valores de item e eventos de um Zabbix server para um broker Kafka.

2\. Defina o número necessário de workers de conector no Zabbix ajustando o parâmetro [`StartConnectors`](/manual/appendix/config/zabbix_server#startconnectors) em `zabbix_server.conf`.
O número de workers de conector deve corresponder (ou exceder, se sessões concorrentes forem mais de 1) à contagem de conectores configurada no frontend do Zabbix.
Em seguida, reinicie o Zabbix server.

3\. Configure um novo conector no frontend do Zabbix (*Administração* > *Geral* > *Conectores*) e recarregue o cache do server com o comando `zabbix_server -R config_cache_reload`.

![](../../../../assets/en/manual/config/connector.png){width="600"}

Os campos obrigatórios são marcados com um asterisco.

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Insira o nome do conector.|
|*Tipo de dado*|Selecione o tipo de dado para streaming:<br>**Valores de item** - faz streaming dos valores de item do Zabbix para sistemas externos;<br>**Eventos** - faz streaming de eventos do Zabbix para sistemas externos.|
|*URL*|Insira a URL do receiver. Macros de usuário são suportadas.|
|*Filtro de tag*|Exporte apenas valores de item ou eventos que correspondam ao filtro de tag. Se não definido, exporta tudo.<br>É possível incluir e também excluir tags e valores de tag específicos. Várias condições podem ser definidas. A correspondência do nome da tag é sempre sensível a maiúsculas e minúsculas.<br><br>Há vários operadores disponíveis para cada condição:<br>**Existe** - inclui os nomes de tag especificados;<br>**Igual** - inclui os nomes e valores de tag especificados (sensível a maiúsculas e minúsculas);<br>**Contém** - inclui os nomes de tag especificados onde os valores de tag contêm a string inserida (correspondência de substring, insensível a maiúsculas e minúsculas);<br>**Não existe** - exclui os nomes de tag especificados;<br>**Não é igual** - exclui os nomes e valores de tag especificados (sensível a maiúsculas e minúsculas);<br>**Não contém** - exclui os nomes de tag especificados onde os valores de tag contêm a string inserida (correspondência de substring, insensível a maiúsculas e minúsculas).<br><br>Existem dois tipos de cálculo para as condições:<br>**E/Ou** - todas as condições devem ser atendidas, condições com o mesmo nome de tag serão agrupadas pela condição Ou;<br>**Ou** - basta que uma condição seja atendida.|
|*Tipo de informação*|Selecione o tipo de informação (numérico (sem sinal), numérico (float), caractere, etc.), pelo qual filtrar os valores de item que o conector deve transmitir.<br>Este campo está disponível se o *Tipo de dado* estiver definido como "Valores de item".|
|*Autenticação HTTP*|Selecione a opção de autenticação:<br>**Nenhuma** - nenhuma autenticação usada;<br>**Básica** - autenticação básica é usada;<br>**NTLM** - autenticação NTLM ([Windows NT LAN Manager](http://en.wikipedia.org/wiki/NTLM)) é usada;<br>**Kerberos** - autenticação Kerberos é usada (veja também: [Configurando Kerberos com Zabbix](/manual/appendix/items/kerberos));<br>**Digest** - autenticação Digest é usada;<br>**Bearer** - autenticação Bearer é usada.|
|*Nome de usuário*|Insira o nome do usuário (até 255 caracteres). Macros de usuário são suportadas.<br>Este campo está disponível se *Autenticação HTTP* estiver definido como "Básica", "NTLM", "Kerberos" ou "Digest".|
|*Senha*|Insira a senha do usuário (até 255 caracteres). Macros de usuário são suportadas.<br>Este campo está disponível se *Autenticação HTTP* estiver definido como "Básica", "NTLM", "Kerberos" ou "Digest".|
|*Token Bearer*|Insira o token Bearer. Macros de usuário são suportadas.<br>Este campo está disponível e é obrigatório se *Autenticação HTTP* estiver definido como "Bearer".|
|*Configuração avançada*|Clique no rótulo *Configuração avançada* para exibir as opções de configuração avançada (veja abaixo).|
|*Máx. registros por mensagem*|Especifique o número máximo de valores ou eventos que podem ser transmitidos em uma mensagem.|
|*Sessões concorrentes*|Selecione o número de processos de envio a serem executados para este conector. Até 100 sessões podem ser especificadas; o valor padrão é "1".|
|*Tentativas*|Número de tentativas para transmitir dados. Até 5 tentativas podem ser especificadas; o valor padrão é "1".|
|*Intervalo de tentativas*|Especifique quanto tempo o conector deve aguardar após uma tentativa malsucedida de transmitir dados. Até 10s podem ser especificados; o valor padrão é "5s".<br>Este campo está disponível se *Tentativas* estiver definido como "2" ou mais.<br>Tentativas malsucedidas são aquelas em que o estabelecimento de uma conexão falhou ou em que o código de resposta HTTP não é 200, 201, 202, 203, 204. As novas tentativas são **acionadas** em caso de erros de comunicação ou quando o código de resposta HTTP não é 200, 201, 202, 203, 204, 400, 401, 403, 404, 405, 415, 422. Redirecionamentos são seguidos, então 302 -> 200 é uma resposta positiva; enquanto 302 -> 503 acionará uma nova tentativa.|
|*Timeout*|Especifique o timeout da mensagem (1-60 segundos, padrão - 5 segundos).<br>Sufixos de tempo são suportados, por exemplo, 30s, 1m. Macros de usuário são suportadas.|
|*Proxy HTTP*|Você pode especificar um proxy HTTP para usar no seguinte formato:<br>`[protocol://][username[:password]@]proxy.example.com[:port]`<br>Macros de usuário são suportadas.<br><br>O prefixo opcional `protocol://` pode ser usado para especificar protocolos de proxy alternativos (o suporte ao prefixo de protocolo foi adicionado no cURL 7.21.7). Sem protocolo especificado, o proxy será tratado como um proxy HTTP. Por padrão, a porta 1080 será usada.<br><br>Se *Proxy HTTP* for especificado, o proxy substituirá as variáveis de ambiente relacionadas ao proxy, como `http_proxy`, `HTTPS_PROXY`. Se não for especificado, o proxy não substituirá as variáveis de ambiente relacionadas ao proxy. O valor inserido é passado como está, sem verificação de sanidade.<br>Você também pode inserir um endereço de proxy SOCKS. Se você especificar o protocolo errado, a conexão falhará e o item se tornará não suportado.<br><br>Observe que apenas autenticação simples é suportada com proxy HTTP.|
|*Verificar SSL peer*|Marque a caixa de seleção para verificar o certificado SSL do servidor web.<br>O certificado do servidor será automaticamente obtido do local da autoridade certificadora (CA) do sistema. Você pode substituir o local dos arquivos CA usando o parâmetro de configuração do Zabbix server ou proxy [`SSLCALocation`](/manual/appendix/config/zabbix_server#sslcalocation).|
|*Verificar host SSL*|Marque a caixa de seleção para verificar se o campo *Common Name* ou o campo *Subject Alternate Name* do certificado do servidor web corresponde.<br>Isso define a opção cURL [`CURLOPT_SSL_VERIFYHOST`](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html).|
|*Arquivo de certificado SSL*|Nome do arquivo de certificado SSL usado para autenticação do cliente. O arquivo de certificado deve estar no formato PEM^1^. Macros de usuário são suportadas.<br>Se o arquivo de certificado também contiver a chave privada, deixe o campo *Arquivo de chave SSL* vazio. Se a chave estiver criptografada, especifique a senha no campo *Senha da chave SSL*. O diretório que contém este arquivo é especificado pelo parâmetro de configuração do Zabbix server ou proxy [`SSLCertLocation`](/manual/appendix/config/zabbix_server#sslcertlocation).|
|*Arquivo de chave SSL*|Nome do arquivo de chave privada SSL usado para autenticação do cliente. O arquivo de chave privada deve estar no formato PEM^1^. Macros de usuário são suportadas.<br>O diretório que contém este arquivo é especificado pelo parâmetro de configuração do Zabbix server ou proxy [`SSLKeyLocation`](/manual/appendix/config/zabbix_server#sslkeylocation).|
|*Senha da chave SSL*|Senha do arquivo de chave privada SSL. Macros de usuário são suportadas.|
|*Descrição*|Insira a descrição do conector.|
|*Habilitado*|Marque a caixa de seleção para habilitar o conector.|

Quando o conector Kafka é configurado com uma lista separada por vírgulas de endereços de bootstrap broker (por exemplo, `Kafka.URL=kafka1.example.com:9093,kafka2.example.com:9093`), o cliente Kafka se conecta ao(s) broker(s) que respondem primeiro e usa seus metadados de cluster.
Se a lista contiver endereços de diferentes clusters Kafka, apenas o cluster que responder mais rápido será usado e outros endereços serão registrados como indisponíveis; como resultado, avisos de inicialização como o seguinte podem aparecer mesmo que o conector esteja conectado:

```default
kafka cluster connected, but broker(s) "kafka1.example.com:9093, kafka2.example.com:9093" unavailable; will retry on message send if active brokers fail 
```

Em alguns ambientes (redes privadas, redes de contêineres ou configurações DNS/hosts não padrão), nomes de host ou IPs podem ser resolvidos para endereços de loopback (por exemplo, `127.0.0.1`/`localhost`) ou serem normalizados pelo cliente, o que pode tornar esses avisos enganosos.
Para reduzir a confusão, certifique-se de que todos os endereços `Kafka.URL` pertençam ao mesmo cluster Kafka, verifique a resolução DNS a partir do host do conector e os `advertised.listeners` dos brokers, e prefira endereços que resolvam para o endereço anunciado do broker.

[comment]: # ({/c58b149e-cfad3c2f})

[comment]: # ({3208b284-b67df609})
#### Protocolo

A comunicação entre o server e o receptor é feita via HTTP usando REST API, NDJSON, "Content-Type: application/x-ndjson".

Para mais detalhes, consulte [Protocolo de exportação de JSON delimitado por nova linha](/manual/appendix/protocols/real_time_export).

[comment]: # ({/3208b284-b67df609})

[comment]: # ({fd0d393d-ae5d9204})
##### Solicitação do servidor

Exemplo de valores de item em streaming:

```json
POST /v1/history HTTP/1.1
Host: localhost:8080
Accept: */*
Accept-Encoding: deflate, gzip, br, zstd
Content-Length: 628
Content-Type: application/x-ndjson
 
{"host":{"host":"Zabbix server","name":"Zabbix server"},"groups":["Zabbix servers"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":44457,"name":"foo","clock":1673454303,"ns":800155804,"value":0,"type":3}
{"host":{"host":"Zabbix server","name":"Zabbix server"},"groups":["Zabbix servers"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":44457,"name":"foo","clock":1673454303,"ns":832290669,"value":1,"type":3}
{"host":{"host":"Zabbix server","name":"Zabbix server"},"groups":["Zabbix servers"],"item_tags":[{"tag":"bar","value":"test"}],"itemid":44458,"name":"bar","clock":1673454303,"ns":867770366,"value":123,"type":3}
```

Exemplo de eventos em streaming:

```json
POST /v1/events HTTP/1.1
Host: localhost:8080
Accept: */*
Accept-Encoding: deflate, gzip, br, zstd
Content-Length: 333
Content-Type: application/x-ndjson
 
{"clock":1673454303,"ns":800155804,"value":1,"eventid":5,"name":"trigger for foo being 0","severity":0,"hosts":[{"host":"Zabbix server","name":"Zabbix server"}],"groups":["Zabbix servers"],"tags":[{"tag":"foo_trig","value":"test"},{"tag":"foo","value":"test"}]}
{"clock":1673454303,"ns":832290669,"value":0,"eventid":6,"p_eventid":5}
```

[comment]: # ({/fd0d393d-ae5d9204})

[comment]: # ({9721b59d-89101d44})
##### Resposta do receptor

A resposta consiste no código de status da resposta HTTP e no payload JSON.
O código de status da resposta HTTP deve ser "200", "201", "202", "203" ou "204" para solicitações que foram tratadas com sucesso, outros para solicitações com falha.

Exemplo de sucesso:

```json
localhost:8080/v1/history": HTTP/1.1 200 OK
Date: Wed, 11 Jan 2023 16:40:30 GMT
Content-Length: 0
```

Exemplo com erros:

```json
localhost:8080/v1/history": HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Date: Wed, 11 Jan 2023 17:07:36 GMT
Content-Length: 55
 
{"error":"invalid character '{' after top-level value"}
```

[comment]: # ({/9721b59d-89101d44})
