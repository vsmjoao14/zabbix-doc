[comment]: # ({eb22f00a-eb22f00a})
# 16 Agente HTTP

[comment]: # ({/eb22f00a-eb22f00a})

[comment]: # ({d15d6778-a236c83a})
#### Visão geral

Este tipo de item permite a coleta de dados usando o protocolo HTTP/HTTPS.
A captura também é possível usando a utilidade [Zabbix sender](/manual/concepts/sender) ou o [protocolo](/manual/appendix/protocols/zabbix_sender) do Zabbix sender (para enviar dados ao Zabbix server ou proxy), ou usando o método de API [`history.push`](/manual/api/reference/history/push) (para enviar dados ao Zabbix server).

As verificações de item HTTP são executadas pelo Zabbix server. No entanto, quando os hosts são monitorados por um Zabbix proxy, as verificações de item HTTP são executadas pelo proxy.

As verificações de item HTTP não requerem nenhum agent em execução no host sendo monitorado.

O agent HTTP suporta tanto HTTP quanto HTTPS. O Zabbix seguirá redirecionamentos opcionalmente (veja a opção *Seguir redirecionamentos* abaixo). O número máximo de redirecionamentos é definido em 10 (usando a opção cURL CURLOPT\_MAXREDIRS).

::: noteimportant
O Zabbix server/proxy deve ser inicialmente configurado com suporte a cURL (libcurl).
:::

As verificações HTTP são executadas de forma assíncrona - não é necessário receber a resposta de uma solicitação antes que outras verificações sejam iniciadas. A resolução de DNS também é assíncrona.

A concorrência máxima de verificações assíncronas é 1000 (definida por [MaxConcurrentChecksPerPoller](/manual/appendix/config/zabbix_server#maxconcurrentchecksperpoller)).

O número de pollers assíncronos de agent HTTP é definido pelo parâmetro [StartHTTPAgentPollers](/manual/appendix/config/zabbix_server#starthttpagentpollers).

O recurso de conexões persistentes do cURL foi adicionado às verificações de agent HTTP a partir do Zabbix 7.0.

[comment]: # ({/d15d6778-a236c83a})

[comment]: # ({a7e2c4f5-11697b04})
#### Configuração

Para configurar um item HTTP:

-   Vá para: *Coleta de dados* → *Hosts*
-   Clique em *Itens* na linha do host
-   Clique em *Criar item*
-   Insira os parâmetros do item no formulário

![](../../../../../assets/en/manual/config/items/itemtypes/http_item.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Os campos que exigem informações específicas para itens HTTP são:

|Parâmetro|Descrição|
|--|--------|
|*Tipo*|Selecione **HTTP agent** aqui.|
|*Chave*|Insira uma chave de item exclusiva.|
|*URL*|URL para conectar e recuperar dados. Por exemplo:<br>https://www.exemplo.com.br<br>http://www.exemplo.com.br/download<br>Nomes de domínio podem ser especificados em caracteres Unicode. Eles são automaticamente convertidos para ASCII (punycode) ao executar a verificação HTTP.<br>O botão *Analisar* pode ser usado para separar campos de consulta opcionais (como ?name=Admin&password=mypassword) da URL, movendo os atributos e valores para *Campos de consulta* para codificação automática da URL.<br>Limitado a 2048 caracteres.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_URL](https://curl.haxx.se/libcurl/c/CURLOPT_URL.html).|
|*Campos de consulta*|Variáveis para a URL (veja acima).<br>Especificadas como pares de atributo e valor.<br>Os valores são codificados automaticamente na URL. Valores de macros são resolvidos e então codificados automaticamente na URL.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_URL](https://curl.haxx.se/libcurl/c/CURLOPT_URL.html).|
|*Tipo de requisição*|Selecione o tipo de método de requisição: *GET*, *POST*, *PUT* ou *HEAD*|
|*Tipo de corpo da requisição*|Selecione o tipo de corpo da requisição:<br>**Dados brutos** - corpo de requisição HTTP personalizado, macros são substituídas, mas nenhuma codificação é realizada<br>**Dados JSON** - corpo de requisição HTTP em formato JSON. Macros podem ser usadas como string, número, true e false; macros usadas como strings devem estar entre aspas duplas. Valores de macros são resolvidos e então escapados automaticamente. Se "Content-Type" não for especificado nos cabeçalhos, será definido como "Content-Type: application/json"<br>**Dados XML** - corpo de requisição HTTP em formato XML. Macros podem ser usadas como nó de texto, atributo ou seção CDATA. Valores de macros são resolvidos e então escapados automaticamente em um nó de texto e atributo. Se "Content-Type" não for especificado nos cabeçalhos, será definido como "Content-Type: application/xml"<br>*Nota* que selecionar *Dados XML* requer libxml2.|
|*Corpo da requisição*|Insira o corpo da requisição.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.|
|*Cabeçalhos*|Cabeçalhos HTTP personalizados que serão enviados ao executar uma requisição.<br>Especificados como pares de atributo e valor.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_HTTPHEADER](https://curl.haxx.se/libcurl/c/CURLOPT_HTTPHEADER.html).|
|*Códigos de status requeridos*|Lista de códigos de status HTTP esperados. Se o Zabbix receber um código que não está na lista, o item se tornará não suportado. Se vazio, nenhuma verificação é realizada.<br>Por exemplo: 200,201,210-299<br>Macros suportadas na lista: macros de usuário, macros de descoberta de baixo nível.<br>Isso usa a opção cURL [CURLINFO\_RESPONSE\_CODE](https://curl.haxx.se/libcurl/c/CURLINFO_RESPONSE_CODE.html).|
|*Seguir redirecionamentos*|Marque a caixa de seleção para seguir redirecionamentos HTTP.<br>Isso define a opção cURL [CURLOPT\_FOLLOWLOCATION](https://curl.haxx.se/libcurl/c/CURLOPT_FOLLOWLOCATION.html).|
|*Modo de recuperação*|Selecione a parte da resposta que deve ser recuperada:<br>**Corpo** - apenas o corpo<br>**Cabeçalhos** - apenas os cabeçalhos<br>**Corpo e cabeçalhos** - corpo e cabeçalhos|
|*Converter para JSON*|Os cabeçalhos são salvos como pares de atributo e valor sob a chave "header" se o *Modo de recuperação* não estiver definido como *Corpo*.<br>Se 'Content-Type: application/json' for encontrado, o corpo será salvo como um objeto, caso contrário, será armazenado como string, por exemplo:<br>![](../../../../../assets/en/manual/config/items/itemtypes/http_conv_json.png)|
|*Proxy HTTP*|Você pode especificar um proxy HTTP para usar, usando o formato `[protocol://][username[:password]@]proxy.exemplo.com.br[:port]`.<br>O prefixo opcional `protocol://` pode ser usado para especificar protocolos de proxy alternativos (por exemplo, https, socks4, socks5; veja a [documentação](https://curl.haxx.se/libcurl/c/CURLOPT_PROXY.html); o suporte ao prefixo de protocolo foi adicionado no cURL 7.21.7). Sem protocolo especificado, o proxy será tratado como um proxy HTTP. Se você especificar o protocolo errado, a conexão falhará e o item se tornará não suportado.<br>Por padrão, a porta 1080 será usada.<br>Se especificado, o proxy substituirá as variáveis de ambiente relacionadas a proxy, como http\_proxy, HTTPS\_PROXY. Se não especificado, o proxy não substituirá as variáveis de ambiente relacionadas a proxy. O valor inserido é passado "como está", sem verificação de sanidade.<br>*Nota* que apenas autenticação simples é suportada com proxy HTTP.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_PROXY](https://curl.haxx.se/libcurl/c/CURLOPT_PROXY.html).|
|*Autenticação HTTP*|Selecione a opção de autenticação:<br>**Nenhuma** - nenhuma autenticação usada;<br>**Básica** - autenticação básica é usada;<br>**NTLM** - autenticação NTLM ([Windows NT LAN Manager](http://en.wikipedia.org/wiki/NTLM)) é usada;<br>**Kerberos** - autenticação Kerberos é usada (veja também: [Configurando Kerberos com Zabbix](/manual/appendix/items/kerberos));<br>**Digest** - autenticação Digest é usada.<br>Isso define a opção cURL [CURLOPT\_HTTPAUTH](https://curl.haxx.se/libcurl/c/CURLOPT_HTTPAUTH.html).|
|*Nome de usuário*|Insira o nome de usuário (até 255 caracteres).<br>Este campo está disponível se *Autenticação HTTP* estiver definido como Básica, NTLM, Kerberos ou Digest. Macros de usuário e macros de descoberta de baixo nível são suportadas. |
|*Senha*|Insira a senha do usuário (até 255 caracteres).<br>Este campo está disponível se *Autenticação HTTP* estiver definido como Básica, NTLM, Kerberos ou Digest. Macros de usuário e macros de descoberta de baixo nível são suportadas. |
|*Verificar SSL peer*|Marque a caixa de seleção para verificar o certificado SSL do servidor web. O certificado do servidor será automaticamente obtido do local da autoridade certificadora (CA) do sistema. Você pode substituir o local dos arquivos CA usando o parâmetro de configuração do Zabbix server ou proxy SSLCALocation.<br>Isso define a opção cURL [CURLOPT\_SSL\_VERIFYPEER](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html).|
|*Verificar host SSL*|Marque a caixa de seleção para verificar se o campo Common Name ou o campo Subject Alternate Name do certificado do servidor web corresponde.<br>Isso define a opção cURL [CURLOPT\_SSL\_VERIFYHOST](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html).|
|*Arquivo de certificado SSL*|Nome do arquivo de certificado SSL usado para autenticação do cliente. O arquivo de certificado deve estar no formato PEM^1^. Se o arquivo de certificado também contiver a chave privada, deixe o campo de arquivo de chave SSL vazio. Se a chave estiver criptografada, especifique a senha no campo de senha da chave SSL. O diretório que contém este arquivo é especificado pelo parâmetro de configuração do Zabbix server ou proxy SSLCertLocation.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_SSLCERT](http://curl.haxx.se/libcurl/c/CURLOPT_SSLCERT.html).|
|*Arquivo de chave SSL*|Nome do arquivo de chave privada SSL usado para autenticação do cliente. O arquivo de chave privada deve estar no formato PEM^1^. O diretório que contém este arquivo é especificado pelo parâmetro de configuração do Zabbix server ou proxy SSLKeyLocation.<br>Macros suportadas: {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}, {ITEM.KEY.ORIG}, macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_SSLKEY](http://curl.haxx.se/libcurl/c/CURLOPT_SSLKEY.html).|
|*Senha da chave SSL*|Senha do arquivo de chave privada SSL.<br>Macros suportadas: macros de usuário, macros de descoberta de baixo nível.<br>Isso define a opção cURL [CURLOPT\_KEYPASSWD](http://curl.haxx.se/libcurl/c/CURLOPT_KEYPASSWD.html).|
|*Timeout*|O Zabbix não gastará mais do que o tempo definido no processamento da URL (1-600 segundos). Na verdade, este parâmetro define o tempo máximo para fazer uma conexão com a URL e o tempo máximo para executar uma requisição HTTP. Portanto, o Zabbix não gastará mais do que 2 x *Timeout* segundos em uma verificação.<br>Isso define a opção cURL [CURLOPT\_TIMEOUT](https://curl.haxx.se/libcurl/c/CURLOPT_TIMEOUT.html).<br>Para mais informações sobre o parâmetro *Timeout*, veja [atributos gerais do item](/manual/config/items/item#configuration).|
|*Habilitar trapping*|Com esta caixa de seleção marcada, o item também funcionará como um item trapper e aceitará dados enviados ao Zabbix server ou proxy usando a utilidade [Zabbix sender](/manual/concepts/sender) ou o [protocolo](/manual/appendix/protocols/zabbix_sender) do Zabbix sender, ou aceitará dados enviados ao Zabbix server usando o método de API [`history.push`](/manual/api/reference/history/push). Para mais informações sobre envio de dados, veja: [Itens trapper](/manual/config/items/itemtypes/trapper#sending-data).|
|*Hosts permitidos*|Visível apenas se a caixa de seleção *Habilitar trapping* estiver marcada.<br>Lista de endereços IP separados por vírgula, opcionalmente em notação CIDR, ou nomes DNS.<br>Se especificado, conexões recebidas serão aceitas apenas dos hosts listados aqui.<br>Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente e '::/0' permitirá qualquer endereço IPv4 ou IPv6.<br>'0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.<br>Observe que "endereços IPv6 compatíveis com IPv4" (prefixo 0000::/96) são suportados, mas obsoletos pelo [RFC4291](https://tools.ietf.org/html/rfc4291#section-2.5.5).<br>Exemplo: 127.0.0.1, 192.168.1.0/24, 192.168.3.1-255, 192.168.1-10.1-255, ::1,2001:db8::/32, mysqlserver1, zabbix.exemplo.com.br, {HOST.HOST}<br>Espaços e [macros de usuário](/manual/config/macros/user_macros) são permitidos neste campo.<br>Macros de host: {HOST.HOST}, {HOST.NAME}, {HOST.IP}, {HOST.DNS}, {HOST.CONN} são permitidas neste campo.|

::: notetip
Se o campo *Proxy HTTP* for deixado em branco, outra maneira de
usar um proxy HTTP é definir variáveis de ambiente relacionadas a proxy.

Para HTTP - defina a variável de ambiente `http_proxy` para o usuário do Zabbix server. Por exemplo:<br>
`http_proxy=http://proxy_ip:proxy_port`.

Para HTTPS - defina a variável de ambiente `HTTPS_PROXY`. Por exemplo:<br>
`HTTPS_PROXY=http://proxy_ip:proxy_port`. Mais detalhes estão disponíveis executando
o comando de shell: *\# man curl*.
:::

::: noteimportant
 \[1\] O Zabbix suporta arquivos de certificado e chave privada
apenas no formato PEM. Caso você tenha seu certificado e
dados de chave privada em um arquivo no formato PKCS \#12 (normalmente com extensão \*.p12 ou
\*.pfx), você pode gerar o arquivo PEM a partir dele usando os seguintes
comandos:

    openssl pkcs12 -in ssl-cert.p12 -clcerts -nokeys -out ssl-cert.pem
    openssl pkcs12 -in ssl-cert.p12 -nocerts -nodes  -out ssl-cert.key


:::

[comment]: # ({/a7e2c4f5-11697b04})

[comment]: # ({4c860844-4c860844})
#### Exemplos

[comment]: # ({/4c860844-4c860844})

[comment]: # ({158d2fe1-67d717da})
##### Exemplo 1

Envie solicitações GET simples para recuperar dados de serviços como
Elasticsearch:

-   Crie um item GET com URL: `localhost:9200/?pretty`
-   Observe a resposta:

```json
    {
      "name" : "YQ2VAY-",
      "cluster_name" : "elasticsearch",
      "cluster_uuid" : "kH4CYqh5QfqgeTsjh2F9zg",
      "version" : {
        "number" : "6.1.3",
        "build_hash" : "af51318",
        "build_date" : "2018-01-26T18:22:55.523Z",
        "build_snapshot" : false,
        "lucene_version" : "7.1.0",
        "minimum_wire_compatibility_version" : "5.6.0",
        "minimum_index_compatibility_version" : "5.0.0"
      },
      "tagline" : "You know, for search"
    }
```

-   Agora extraia o número da versão usando uma etapa de pré-processamento JSONPath:
    `$.version.number`

[comment]: # ({/158d2fe1-67d717da})

[comment]: # ({fa9f3600-712fb81c})
##### Exemplo 2

Envie solicitações POST simples para recuperar dados de serviços como
Elasticsearch:

-   Crie um item POST com a URL:
    `http://localhost:9200/str/values/_search?scroll=10s`
-   Configure o seguinte corpo POST para obter a carga do processador (média de 1 min por núcleo)

```json
    {
        "query": {
            "bool": {
                "must": [{
                    "match": {
                        "itemid": 28275
                    }
                }],
                "filter": [{
                    "range": {
                        "clock": {
                            "gt": 1517565836,
                            "lte": 1517566137
                        }
                    }
                }]
            }
        }
    }
```

-   Recebido:

```json
    {
        "_scroll_id": "DnF1ZXJ5VGhlbkZldGNoBQAAAAAAAAAkFllRMlZBWS1UU1pxTmdEeGVwQjRBTFEAAAAAAAAAJRZZUTJWQVktVFNacU5nRHhlcEI0QUxRAAAAAAAAACYWWVEyVkFZLVRTWnFOZ0R4ZXBCNEFMUQAAAAAAAAAnFllRMlZBWS1UU1pxTmdEeGVwQjRBTFEAAAAAAAAAKBZZUTJWQVktVFNacU5nRHhlcEI0QUxR",
        "took": 18,
        "timed_out": false,
        "_shards": {
            "total": 5,
            "successful": 5,
            "skipped": 0,
            "failed": 0
        },
        "hits": {
            "total": 1,
            "max_score": 1.0,
            "hits": [{
                "_index": "dbl",
                "_type": "values",
                "_id": "dqX9VWEBV6sEKSMyk6sw",
                "_score": 1.0,
                "_source": {
                    "itemid": 28275,
                    "value": "0.138750",
                    "clock": 1517566136,
                    "ns": 25388713,
                    "ttl": 604800
                }
            }]
        }
    }
```

-   Agora use uma etapa de pré-processamento JSONPath para obter o valor do item:
    `$.hits.hits[0]._source.value`

[comment]: # ({/fa9f3600-712fb81c})

[comment]: # ({9538274c-f480040f})
##### Exemplo 3

Verificando se a API do Zabbix está ativa, usando
[apiinfo.version](/manual/api/reference/apiinfo/version).

-   Configuração do item:

![](../../../../../assets/pt/manual/config/items/itemtypes/example3_a.png){width="600"}

Observe o uso do método POST com dados JSON, definindo os cabeçalhos da solicitação
e solicitando o retorno apenas dos cabeçalhos:

-   Pré-processamento do valor do item com expressão regular para obter o código HTTP:

![](../../../../../assets/pt/manual/config/items/itemtypes/example3_b.png)

-   Verificando o resultado em *Últimos dados*:

![](../../../../../assets/pt/manual/config/items/itemtypes/example3_c.png){width="600"}

[comment]: # ({/9538274c-f480040f})

[comment]: # ({ec243a91-466eee2b})
##### Exemplo 4

Recuperando informações meteorológicas conectando-se ao serviço público Openweathermap.

-   Configure um item mestre para coleta de dados em massa em um único JSON:

![](../../../../../assets/en/manual/config/items/itemtypes/example4_a.png){width="600"}

Observe o uso de macros nos campos de consulta. Consulte a [API do Openweathermap](https://openweathermap.org/current) para saber como preenchê-los.

Exemplo de JSON retornado em resposta ao agente HTTP:

```json
{
    "body": {
        "coord": {
            "lon": 40.01,
            "lat": 56.11
        },
        "weather": [{
            "id": 801,
            "main": "Clouds",
            "description": "few clouds",
            "icon": "02n"
        }],
        "base": "stations",
        "main": {
            "temp": 15.14,
            "pressure": 1012.6,
            "humidity": 66,
            "temp_min": 15.14,
            "temp_max": 15.14,
            "sea_level": 1030.91,
            "grnd_level": 1012.6
        },
        "wind": {
            "speed": 1.86,
            "deg": 246.001
        },
        "clouds": {
            "all": 20
        },
        "dt": 1526509427,
        "sys": {
            "message": 0.0035,
            "country": "RU",
            "sunrise": 1526432608,
            "sunset": 1526491828
        },
        "id": 487837,
        "name": "Stavrovo",
        "cod": 200
    }
}
```

A próxima tarefa é configurar itens dependentes que extraem dados do JSON.

-   Configure um item dependente de exemplo para umidade:

![](../../../../../assets/en/manual/config/items/itemtypes/example4_b.png)

Outras métricas meteorológicas, como 'Temperatura', são adicionadas da mesma maneira.

-   Pré-processamento de valor de item dependente de exemplo com JSONPath:

![](../../../../../assets/en/manual/config/items/itemtypes/example4_c.png)

-   Verifique o resultado dos dados meteorológicos em *Últimos dados*:

![](../../../../../assets/en/manual/config/items/itemtypes/example4_d.png){width="600"}

[comment]: # ({/ec243a91-466eee2b})

[comment]: # ({530cea3c-44596b14})
##### Exemplo 5

Conectando-se à página de status do Nginx e obtendo suas métricas em lote.

-   Configure o Nginx seguindo o [guia
    oficial](https://nginx.ru/en/docs/http/ngx_http_stub_status_module.html).
-   Configure um item mestre para coleta de dados em lote:

![](../../../../../assets/en/manual/config/items/itemtypes/example5_a.png){width="600"}

Exemplo de saída do status do Nginx:

    Active connections: 1 Active connections:
    server accepts handled requests
     52 52 52 
    Reading: 0 Writing: 1 Waiting: 0

A próxima tarefa é configurar os itens dependentes que extraem os dados.

-   Configure um item dependente de exemplo para requisições por segundo:

![](../../../../../assets/en/manual/config/items/itemtypes/example5_b.png)

-   Exemplo de pré-processamento de valor de item dependente com expressão regular
    `server accepts handled requests\s+([0-9]+) ([0-9]+) ([0-9]+)`:

![](../../../../../assets/en/manual/config/items/itemtypes/example5_c.png){width="600"}

-   Verifique o resultado completo do módulo stub em *Últimos dados*:

![](../../../../../assets/en/manual/config/items/itemtypes/example5_d.png){width="600"}

[comment]: # ({/530cea3c-44596b14})
