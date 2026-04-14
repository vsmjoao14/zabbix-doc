[comment]: # aside: 1

[comment]: # ({f8bd2be0-d96a863c})
# Objeto Connector

Os seguintes objetos estão diretamente relacionados à API `connector`.

[comment]: # ({/f8bd2be0-d96a863c})

[comment]: # ({976b2c23-bb03100b})
### Conector

O objeto conector possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|connectorid|ID|ID do conector.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do conector.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|url|string|URL do endpoint, ou seja, URL do receptor.<br>Macros de usuário são suportadas.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|protocol|integer|Protocolo de comunicação.<br><br>Valores possíveis:<br>0 - *(padrão)* Zabbix Streaming Protocol v1.0.|
|data\_type|integer|Tipo de dado.<br><br>Valores possíveis:<br>0 - *(padrão)* Valores de item;<br>1 - Eventos.|
|item\_value\_type|integer|Uma soma dos tipos de valores de item a serem enviados.<br><br>Valores possíveis:<br>1 - Numérico (float);<br>2 - Caractere;<br>4 - Log;<br>8 - Numérico (sem sinal);<br>16 - Texto;<br>32 - Binário (suportado desde o Zabbix 7.0.5).<br><br>Padrão: 31 - Todos os tipos de item (exceto binário).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `data_type` estiver definido como "Valores de item".|
|max\_records|integer|Número máximo de eventos ou itens que podem ser enviados em uma mensagem.<br><br>Valores possíveis: 0-2147483647 (valor máximo de um inteiro assinado de 32 bits).<br><br>Padrão: 0 - Ilimitado.|
|max\_senders|integer|Número de processos de envio a serem executados para este conector.<br><br>Valores possíveis: 1-100.<br><br>Padrão: 1.|
|max\_attempts|integer|Número de tentativas.<br><br>Valores possíveis: 1-5.<br><br>Padrão: 1.|
|attempt\_interval|string|O intervalo entre as tentativas de repetição.<br>Aceita segundos.<br><br>Valores possíveis: 0s-10s.<br><br>Padrão: 5s.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `max_attempts` for maior que 1.|
|timeout|string|Timeout.<br>Sufixos de tempo são suportados (por exemplo, 30s, 1m).<br>Macros de usuário são suportadas.<br><br>Valores possíveis: 1s-60s.<br><br>Padrão: 5s.|
|http\_proxy|string|String de conexão do proxy HTTP(S) fornecida como <br>*\[protocol\]://\[username\[:password\]@\]proxy.example.com\[:port\]*.<br><br>Macros de usuário são suportadas.|
|authtype|integer|Método de autenticação HTTP.<br><br>Valores possíveis:<br>0 - *(padrão)* Nenhum;<br>1 - Básico;<br>2 - NTLM;<br>3 - Kerberos;<br>4 - Digest;<br>5 - Bearer.|
|username|string|Nome de usuário.<br>Macros de usuário são suportadas.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `authtype` estiver definido como "Básico", "NTLM", "Kerberos" ou "Digest"|
|password|string|Senha.<br>Macros de usuário são suportadas.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `authtype` estiver definido como "Básico", "NTLM", "Kerberos" ou "Digest"|
|token|string|Token Bearer.<br>Macros de usuário são suportadas.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `authtype` estiver definido como "Bearer"|
|verify\_peer|integer|Se deve validar que o certificado do host é autêntico.<br><br>Valores possíveis:<br>0 - Não validar;<br>1 - *(padrão)* Validar.|
|verify\_host|integer|Se deve validar que o nome do host para a conexão corresponde ao do certificado do host.<br><br>Valores possíveis:<br>0 - Não validar;<br>1 - *(padrão)* Validar.|
|ssl\_cert\_file|string|Caminho do arquivo da chave pública SSL.<br>Macros de usuário são suportadas.|
|ssl\_key\_file|string|Caminho do arquivo da chave privada SSL.<br>Macros de usuário são suportadas.|
|ssl\_key\_password|string|Senha para o arquivo da chave SSL.<br>Macros de usuário são suportadas.|
|description|text|Descrição do conector.|
|status|integer|Se o conector está habilitado.<br><br>Valores possíveis:<br>0 - Desabilitado;<br>1 - *(padrão)* Habilitado.|
|tags\_evaltype|integer|[Método de avaliação](/manual/config/export/streaming#configuration) das tags.<br><br>Valores possíveis:<br>0 - *(padrão)* And/Or;<br>2 - Or.|

[comment]: # ({/976b2c23-bb03100b})

[comment]: # ({ed42a6bd-228356ed})
### Filtro de tag

O filtro de tag permite exportar apenas valores de item ou eventos correspondentes. Se não for definido, tudo será exportado.
O objeto de filtro de tag possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|operator|integer|[Operador](/manual/config/export/streaming#configuration) da condição.<br><br>Valores possíveis:<br>0 - *(padrão)* Igual;<br>1 - Diferente;<br>2 - Contém;<br>3 - Não contém;<br>12 - Existe;<br>13 - Não existe.|
|value|string|Valor da tag.|

[comment]: # ({/ed42a6bd-228356ed})
