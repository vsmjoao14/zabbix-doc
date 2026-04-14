[comment]: # aside: 1

[comment]: # ({b751c407-a17bb95b})
# Objeto de cenário web

Os seguintes objetos estão diretamente relacionados à API `webcheck`.

[comment]: # ({/b751c407-a17bb95b})

[comment]: # ({24442f22-e60908bb})
### Cenário web

O objeto cenário web possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|httptestid|ID|ID do cenário web.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|hostid|ID|ID do host ao qual o cenário web pertence.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|name|string|Nome do cenário web.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|agent|string|String do agente do usuário que será usada pelo cenário web.<br><br>Padrão: Zabbix|
|authentication|integer|Método de autenticação que será usado pelo cenário web.<br><br>Valores possíveis:<br>0 - *(padrão)* nenhum;<br>1 - autenticação HTTP básica;<br>2 - autenticação NTLM;<br>3 - autenticação Kerberos;<br>4 - autenticação Digest.|
|delay|string|Intervalo de execução do cenário web.<br><br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m, 2h, 1d), ou uma macro de usuário.<br><br>Padrão: 1m.|
|headers|array|[Cabeçalhos HTTP](/manual/api/reference/httptest/object#http-field) que serão enviados ao realizar uma solicitação.|
|http\_password|string|Senha usada para autenticação HTTP básica, NTLM, Kerberos ou Digest.|
|http\_proxy|string|Proxy que será usado pelo cenário web fornecido como *http://\[username\[:password\]@\]proxy.example.com\[:port\]*.|
|http\_user|string|Nome de usuário usado para autenticação HTTP básica, NTLM, Kerberos ou Digest.|
|retries|integer|Número de vezes que um cenário web tentará executar cada etapa antes de falhar.<br><br>Padrão: 1.|
|ssl\_cert\_file|string|Nome do arquivo de certificado SSL usado para autenticação do cliente (deve estar no formato PEM).|
|ssl\_key\_file|string|Nome do arquivo de chave privada SSL usado para autenticação do cliente (deve estar no formato PEM).|
|ssl\_key\_password|string|Senha da chave privada SSL.|
|status|integer|Se o cenário web está habilitado.<br><br>Valores possíveis:<br>0 - *(padrão)* habilitado;<br>1 - desabilitado.|
|templateid|ID|ID do cenário web do template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|variables|array|[Variáveis](/manual/api/reference/httptest/object#http-field) do cenário web.|
|verify\_host|integer|Se deve validar que o nome do host para a conexão corresponde ao do certificado do host.<br><br>Valores possíveis:<br>0 - *(padrão)* ignorar verificação do host;<br>1 - verificar host.|
|verify\_peer|integer|Se deve validar que o certificado do host é autêntico.<br><br>Valores possíveis:<br>0 - *(padrão)* ignorar verificação do peer;<br>1 - verificar peer.|
|uuid|string|Identificador global único, usado para vincular cenários web importados aos já existentes. Gerado automaticamente, se não fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o cenário web pertencer a um template|

[comment]: # ({/24442f22-e60908bb})

[comment]: # ({dcde4da9-eb20f47d})
### Etapa do cenário

O objeto de etapa do cenário define uma verificação específica do cenário web. Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|name|string|Nome da etapa do cenário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|no|integer|Número sequencial da etapa em um cenário web.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|url|string|URL a ser verificada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|follow\_redirects|integer|Se deve seguir redirecionamentos HTTP.<br><br>Valores possíveis:<br>0 - não seguir redirecionamentos;<br>1 - *(padrão)* seguir redirecionamentos.|
|headers|array|[Cabeçalhos HTTP](/manual/api/reference/httptest/object#http-field) que serão enviados ao realizar uma requisição. Os cabeçalhos da etapa do cenário sobrescreverão os cabeçalhos especificados para o cenário web.|
|posts|string/array|Variáveis HTTP POST como uma string (dados brutos do post) ou como um array de [campos HTTP](/manual/api/reference/httptest/object#http-field) (dados de campo de formulário).|
|required|string|Texto que deve estar presente na resposta.|
|retrieve\_mode|integer|Parte da resposta HTTP que a etapa do cenário deve recuperar.<br><br>Valores possíveis:<br>0 - *(padrão)* apenas corpo;<br>1 - apenas cabeçalhos;<br>2 - cabeçalhos e corpo.|
|status\_codes|string|Intervalos de códigos de status HTTP necessários, separados por vírgulas.|
|timeout|string|Tempo limite da requisição em segundos. Aceita segundos, unidade de tempo com sufixo ou uma macro de usuário.<br><br>Padrão: 15s. Máximo: 1h. Mínimo: 1s.|
|variables|array|[Variáveis](/manual/api/reference/httptest/object#http-field) da etapa do cenário.|
|query\_fields|array|Campos de consulta - array de [campos HTTP](/manual/api/reference/httptest/object#http-field) que serão adicionados à URL ao realizar uma requisição.|

[comment]: # ({/dcde4da9-eb20f47d})

[comment]: # ({75483b8b-d69e8b7b})
#### Campo HTTP

O objeto de campo HTTP define o nome e o valor que são usados para especificar as variáveis do cenário web, cabeçalhos HTTP e campos POST ou campos de consulta.
Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|name|string|Nome do cabeçalho/variável/campo POST ou GET.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do cabeçalho/variável/campo POST ou GET.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/75483b8b-d69e8b7b})

[comment]: # ({ec1bbb32-c7ab7fb0})
### Tag de cenário web

O objeto de tag de cenário web possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag do cenário web.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor da tag do cenário web.|

[comment]: # ({/ec1bbb32-c7ab7fb0})
