[comment]: # aside: 1

[comment]: # ({5fa27376-dbb7dd13})
# Objeto de protótipo de item

Os seguintes objetos estão diretamente relacionados à API `itemprototype`.

[comment]: # ({/5fa27376-dbb7dd13})

[comment]: # ({3412822d-36a2631c})
### Protótipo de item

O objeto protótipo de item possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|itemid|ID|ID do protótipo de item.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|delay|string|Intervalo de atualização do protótipo de item.<br><br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m, 2h, 1d) e, opcionalmente, um ou mais [intervalos personalizados](/manual/config/items/item/custom_intervals), todos separados por ponto e vírgula. Os intervalos personalizados podem ser uma mistura de intervalos flexíveis e de agendamento.<br><br>Aceita macros de usuário e macros LLD. Se usado, o valor deve ser uma única macro. Múltiplas macros ou macros misturadas com texto não são suportadas. Intervalos flexíveis podem ser escritos como duas macros separadas por uma barra (por exemplo, `{$FLEX_INTERVAL}/{$FLEX_PERIOD}`).<br><br>Exemplo:<br>`1h;wd1-5h9-18;{$Macro1}/1-7,00:00-24:00;0/6-7,12:00-24:00;{$Macro2}/{$Macro3}`<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Zabbix agent" (0), "Simple check" (3), "Zabbix internal" (5), "External check" (10), "Database monitor" (11), "IPMI agent" (12), "SSH agent" (13), "TELNET agent" (14), "Calculated" (15), "JMX agent" (16), "HTTP agent" (19), "SNMP agent" (20), "Script" (21), "Browser" (22), ou se `type` for definido como "Zabbix agent (active)" (7) e `key_` não contiver "mqtt.get"|
|hostid|ID|ID do host ao qual o protótipo de item pertence.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|interfaceid|ID|ID da interface do host do protótipo de item.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se o protótipo de item pertencer ao host e `type` for definido como "Zabbix agent", "IPMI agent", "JMX agent", "SNMP trap" ou "SNMP agent"<br>- *suportado* se o protótipo de item pertencer ao host e `type` for definido como "Simple check", "External check", "SSH agent", "TELNET agent" ou "HTTP agent"|
|key\_|string|Chave do protótipo de item.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|name|string|Nome do protótipo de item.<br>Suporta macros de usuário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|type|integer|Tipo do protótipo de item.<br><br>Valores possíveis:<br>0 - Zabbix agent;<br>2 - Zabbix trapper;<br>3 - Simple check;<br>5 - Zabbix internal;<br>7 - Zabbix agent (active);<br>10 - External check;<br>11 - Database monitor;<br>12 - IPMI agent;<br>13 - SSH agent;<br>14 - TELNET agent;<br>15 - Calculated;<br>16 - JMX agent;<br>17 - SNMP trap;<br>18 - Dependent item;<br>19 - HTTP agent;<br>20 - SNMP agent;<br>21 - Script;<br>22 - Browser.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|url|string|String de URL.<br>Suporta macros LLD, macros de usuário, {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|value\_type|integer|Tipo de informação do protótipo de item.<br><br>Valores possíveis:<br>0 - numérico float;<br>1 - caractere;<br>2 - log;<br>3 - numérico sem sinal;<br>4 - texto;<br>5 - binário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|allow\_traps|integer|Permitir popular valor de forma semelhante ao item trapper.<br><br>0 - *(padrão)* Não permitir aceitar dados recebidos;<br>1 - Permitir aceitar dados recebidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"|
|authtype|integer|Método de autenticação.<br><br>Valores possíveis se `type` for definido como "SSH agent":<br>0 - *(padrão)* senha;<br>1 - chave pública.<br><br>Valores possíveis se `type` for definido como "HTTP agent":<br>0 - *(padrão)* nenhum;<br>1 - básico;<br>2 - NTLM;<br>3 - Kerberos;<br>4 - Digest.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "SSH agent" ou "HTTP agent"<br>- *somente leitura* para objetos herdados (se `type` for definido como "HTTP agent")|
|description|string|Descrição do protótipo de item.|
|follow\_redirects|integer|Seguir redirecionamentos de resposta ao coletar dados.<br><br>Valores possíveis:<br>0 - Não seguir redirecionamentos;<br>1 - *(padrão)* Seguir redirecionamentos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|headers|array|Array de [cabeçalhos](#http-header) que serão enviados ao executar uma requisição HTTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|history|string|Unidade de tempo de quanto tempo os dados de histórico devem ser armazenados.<br>Também aceita macro de usuário e macro LLD.<br><br>Padrão: 31d.|
|http\_proxy|string|String de conexão do proxy HTTP(S).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|ipmi\_sensor|string|Sensor IPMI.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "IPMI agent" e `key_` não for definido como "ipmi.get"<br>- *suportado* se `type` for definido como "IPMI agent"<br>- *somente leitura* para objetos herdados|
|jmx\_endpoint|string|String de conexão personalizada do JMX agent.<br><br>Padrão: service:jmx:rmi:///jndi/rmi://{HOST.CONN}:{HOST.PORT}/jmxrmi<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "JMX agent"|
|logtimefmt|string|Formato da hora nas entradas de log.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `value_type` for definido como "log"<br>- *somente leitura* para objetos herdados|
|master\_itemid|ID|ID do item mestre.<br>É permitida recursão de até 3 itens dependentes e protótipos de item e contagem máxima de itens dependentes e protótipos de item igual a 29999.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Dependent item"<br>- *somente leitura* para objetos herdados|
|output\_format|integer|Se a resposta deve ser convertida para JSON.<br><br>Valores possíveis:<br>0 - *(padrão)* Armazenar bruto;<br>1 - Converter para JSON.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|params|string|Parâmetros adicionais dependendo do tipo do protótipo de item:<br>- script executado para protótipos de item SSH agent e TELNET agent;<br>- consulta SQL para protótipos de item database monitor;<br>- fórmula para protótipos de item calculated;<br>- o script para protótipos de item script e browser.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Database monitor", "SSH agent", "TELNET agent", "Calculated", "Script" ou "Browser"<br>- *somente leitura* para objetos herdados (se `type` for definido como "Script" ou "Browser")|
|parameters|object/array|Parâmetros adicionais se `type` for definido como "Script" ou "Browser". Array de objetos com propriedades `name` e `value`, onde `name` deve ser único.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "Script" ou "Browser"<br>- *somente leitura* para objetos herdados|
|password|string|Senha para autenticação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "JMX agent" e `username` for definido<br>- *suportado* se `type` for definido como "Simple check", "SSH agent", "TELNET agent", "Database monitor" ou "HTTP agent"<br>- *somente leitura* para objetos herdados (se `type` for definido como "HTTP agent")|
|post\_type|integer|Tipo de corpo de dados postados armazenados na propriedade `posts`.<br><br>Valores possíveis:<br>0 - *(padrão)* Dados brutos.<br>2 - Dados JSON.<br>3 - Dados XML.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|posts|string|Dados do corpo da requisição HTTP(S).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "HTTP agent" e `post_type` for definido como "JSON data" ou "XML data"<br>- *suportado* se `type` for definido como "HTTP agent" e `post_type` for definido como "Raw data"<br>- *somente leitura* para objetos herdados|
|privatekey|string|Nome do arquivo de chave privada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "SSH agent" e `authtype` for definido como "public key"|
|publickey|string|Nome do arquivo de chave pública.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "SSH agent" e `authtype` for definido como "public key"|
|query\_fields|array|Array de [campos de consulta](#http-query-field) que serão enviados ao executar uma requisição HTTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|request\_method|integer|Tipo de método de requisição.<br><br>Valores possíveis:<br>0 - *(padrão)* GET;<br>1 - POST;<br>2 - PUT;<br>3 - HEAD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|retrieve\_mode|integer|Qual parte da resposta deve ser armazenada.<br><br>Valores possíveis se `request_method` for definido como "GET", "POST" ou "PUT":<br>0 - *(padrão)* Corpo;<br>1 - Cabeçalhos;<br>2 - Corpo e cabeçalhos serão armazenados.<br><br>Valores possíveis se `request_method` for definido como "HEAD":<br>1 - Cabeçalhos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|snmp\_oid|string|SNMP OID.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "SNMP agent"<br>- *somente leitura* para objetos herdados|
|ssl\_cert\_file|string|Caminho do arquivo de chave pública SSL.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|ssl\_key\_file|string|Caminho do arquivo de chave privada SSL.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|ssl\_key\_password|string|Senha para o arquivo de chave SSL.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|status|integer|Status do protótipo de item.<br><br>Valores possíveis:<br>0 - *(padrão)* protótipo de item habilitado;<br>1 - protótipo de item desabilitado;<br>3 - protótipo de item não suportado.|
|status\_codes|string|Intervalos de códigos de status HTTP necessários, separados por vírgula.<br>Também suporta macros de usuário ou macros LLD como parte da lista separada por vírgula.<br><br>Exemplo: 200,200-{$M},{$M},200-400<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|templateid|ID|ID do protótipo de item do template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|timeout|string|Tempo limite da requisição de coleta de dados do item.<br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m). Também aceita macros de usuário e macros LLD.<br><br>Faixa de valores possíveis: 1-600s.<br><br>Padrão: "" - usar configurações do proxy/global.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "Zabbix agent" (0), "Simple check" (3) e `key_` não começar com "`vmware.`" e "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "HTTP agent" (19), "SNMP agent" (20) e `snmp_oid` começar com "`walk[`" ou "`get[`", "Script" (21), "Browser" (22)<br>- *somente leitura* para objetos herdados|
|trapper\_hosts|string|Hosts permitidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "Zabbix trapper", ou se `type` for definido como "HTTP agent" e `allow_traps` for definido como "Allow to accept incoming data"|
|trends|string|Unidade de tempo de quanto tempo os dados de tendências devem ser armazenados.<br>Também aceita macro de usuário e macro LLD.<br><br>Padrão: 365d.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `value_type` for definido como "numeric float" ou "numeric unsigned"|
|units|string|Unidades de valor.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `value_type` for definido como "numeric float" ou "numeric unsigned"<br>- *somente leitura* para objetos herdados|
|username|string|Nome de usuário para autenticação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "SSH agent" ou "TELNET agent", ou se `type` for definido como "JMX agent" e `password` for definido<br>- *suportado* se `type` for definido como "Simple check", "Database monitor" ou "HTTP agent"<br>- *somente leitura* para objetos herdados (se `type` for definido como "HTTP agent")|
|uuid|string|Identificador único universal, usado para vincular protótipos de item importados aos já existentes. Gerado automaticamente, se não fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o protótipo de item pertencer a um template|
|valuemapid|ID|ID do mapa de valores associado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `value_type` for definido como "numeric float", "character" ou "numeric unsigned"<br>- *somente leitura* para objetos herdados|
|verify\_host|integer|Se deve validar que o nome do host para a conexão corresponde ao do certificado do host.<br><br>Valores possíveis:<br>0 - *(padrão)* Não validar;<br>1 - Validar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|verify\_peer|integer|Se deve validar que o certificado do host é autêntico.<br><br>Valores possíveis:<br>0 - *(padrão)* Não validar;<br>1 - Validar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|discover|integer|Status de descoberta do protótipo de item.<br><br>Valores possíveis:<br>0 - *(padrão)* novos itens serão descobertos;<br>1 - novos itens não serão descobertos e itens existentes serão marcados como perdidos.|

[comment]: # ({/3412822d-36a2631c})

[comment]: # ({ab5307fa-e73cfd44})
#### Cabeçalho HTTP

O objeto header possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|-----------|---------------------------------------------------|---------|
|name|string|Nome do cabeçalho HTTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do cabeçalho.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/ab5307fa-e73cfd44})

[comment]: # ({5b4177f3-7de2074f})
#### Campo de consulta HTTP

O objeto de campo de consulta define um nome e valor que é usado para especificar um parâmetro de URL.
Ele possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--------|---------------------------------------------------|-----------|
|name|string|Nome do parâmetro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do parâmetro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/5b4177f3-7de2074f})

[comment]: # ({675a81f5-66f440ed})
### Tag de protótipo de item

O objeto de tag de protótipo de item possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag do protótipo de item.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor da tag do protótipo de item.|

[comment]: # ({/675a81f5-66f440ed})

[comment]: # ({a1f4af37-ad34a8b2})
### Pré-processamento de protótipo de item

O objeto de pré-processamento de protótipo de item possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|type|integer|O tipo de opção de pré-processamento.<br><br>Valores possíveis:<br>1 - Multiplicador personalizado;<br>2 - Remover à direita;<br>3 - Remover à esquerda;<br>4 - Remover;<br>5 - Expressão regular;<br>6 - Booleano para decimal;<br>7 - Octal para decimal;<br>8 - Hexadecimal para decimal;<br>9 - Alteração simples;<br>10 - Alteração por segundo;<br>11 - XML XPath;<br>12 - JSONPath;<br>13 - No intervalo;<br>14 - Corresponde à expressão regular;<br>15 - Não corresponde à expressão regular;<br>16 - Verificar erro em JSON;<br>17 - Verificar erro em XML;<br>18 - Verificar erro usando expressão regular;<br>19 - Descartar inalterado;<br>20 - Descartar inalterado com heartbeat;<br>21 - JavaScript;<br>22 - Padrão Prometheus;<br>23 - Prometheus para JSON;<br>24 - CSV para JSON;<br>25 - Substituir;<br>26 - Verificar não suportado;<br>27 - XML para JSON;<br>28 - Valor SNMP walk;<br>29 - SNMP walk para JSON;<br>30 - Valor SNMP get.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|params|string|Parâmetros adicionais usados pela opção de pré-processamento.<br>Múltiplos parâmetros são separados pelo caractere de nova linha (\\n).<br><br>Se `type` estiver definido como "Verificar não suportado", os parâmetros seguem a sintaxe `<scope>[\n<pattern>]`, onde *pattern* é uma expressão regular e *scope* é um dos:<br>-1 - corresponder a qualquer erro;<br>\ 0 - verificar se a mensagem de erro corresponde ao *pattern*;<br>\ 1 - verificar se a mensagem de erro não corresponde ao *pattern*.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "Multiplicador personalizado" (1), "Remover à direita" (2), "Remover à esquerda" (3), "Remover" (4), "Expressão regular" (5), "XML XPath" (11), "JSONPath" (12), "No intervalo" (13), "Corresponde à expressão regular" (14), "Não corresponde à expressão regular" (15), "Verificar erro em JSON" (16), "Verificar erro em XML" (17), "Verificar erro usando expressão regular" (18), "Descartar inalterado com heartbeat" (20), "JavaScript" (21), "Padrão Prometheus" (22), "Prometheus para JSON" (23), "CSV para JSON" (24), "Substituir" (25), "Verificar não suportado" (26), "Valor SNMP walk" (28), "SNMP walk para JSON" (29) ou "Valor SNMP get" (30)|
|error\_handler|integer|Tipo de ação usada em caso de falha na etapa de pré-processamento.<br><br>Valores possíveis:<br>0 - Mensagem de erro definida pelo Zabbix server;<br>1 - Descartar valor;<br>2 - Definir valor personalizado;<br>3 - Definir mensagem de erro personalizada.<br><br>Valores possíveis se `type` estiver definido como "Verificar não suportado":<br>1 - Descartar valor;<br>2 - Definir valor personalizado;<br>3 - Definir mensagem de erro personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "Multiplicador personalizado" (1), "Expressão regular" (5), "Booleano para decimal" (6), "Octal para decimal" (7), "Hexadecimal para decimal" (8), "Alteração simples" (9), "Alteração por segundo" (10), "XML XPath" (11), "JSONPath" (12), "No intervalo" (13), "Corresponde à expressão regular" (14), "Não corresponde à expressão regular" (15), "Verificar erro em JSON" (16), "Verificar erro em XML" (17), "Verificar erro usando expressão regular" (18), "Padrão Prometheus" (22), "Prometheus para JSON" (23), "CSV para JSON" (24), "Verificar não suportado" (26), "XML para JSON" (27), "Valor SNMP walk" (28), "SNMP walk para JSON" (29) ou "Valor SNMP get" (30)|
|error\_handler\_params|string|Parâmetros do manipulador de erro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `error_handler` estiver definido como "Definir valor personalizado" ou "Definir mensagem de erro personalizada"|

Os seguintes parâmetros e manipuladores de erro são suportados para cada tipo de pré-processamento.

|Tipo de pré-processamento|Nome|Parâmetro 1|Parâmetro 2|Parâmetro 3|Manipuladores de erro suportados|
|------------------|----|-----------|-----------|-----------|------------------------|
|1|Multiplicador personalizado|número^1, 6^|<|<|0, 1, 2, 3|
|2|Remover à direita|lista de caracteres^2^|<|<|<|
|3|Remover à esquerda|lista de caracteres^2^|<|<|<|
|4|Remover|lista de caracteres^2^|<|<|<|
|5|Expressão regular|padrão^3^|saída^2^|<|0, 1, 2, 3|
|6|Booleano para decimal|<|<|<|0, 1, 2, 3|
|7|Octal para decimal|<|<|<|0, 1, 2, 3|
|8|Hexadecimal para decimal|<|<|<|0, 1, 2, 3|
|9|Alteração simples|<|<|<|0, 1, 2, 3|
|10|Alteração por segundo|<|<|<|0, 1, 2, 3|
|11|XML XPath|caminho^4^|<|<|0, 1, 2, 3|
|12|JSONPath|caminho^4^|<|<|0, 1, 2, 3|
|13|No intervalo|min^1, 6^|max^1, 6^|<|0, 1, 2, 3|
|14|Corresponde à expressão regular|padrão^3^|<|<|0, 1, 2, 3|
|15|Não corresponde à expressão regular|padrão^3^|<|<|0, 1, 2, 3|
|16|Verificar erro em JSON|caminho^4^|<|<|0, 1, 2, 3|
|17|Verificar erro em XML|caminho^4^|<|<|0, 1, 2, 3|
|18|Verificar erro usando expressão regular|padrão^3^|saída^2^|<|0, 1, 2, 3|
|19|Descartar inalterado|<|<|<|<|
|20|Descartar inalterado com heartbeat|segundos^5, 6^|<|<|<|
|21|JavaScript|script^2^|<|<|<|
|22|Padrão Prometheus|padrão^6, 7^|`value`, `label`, `function`|saída^8, 9^|0, 1, 2, 3|
|23|Prometheus para JSON|padrão^6, 7^|<|<|0, 1, 2, 3|
|24|CSV para JSON|caractere^2^|caractere^2^|0,1|0, 1, 2, 3|
|25|Substituir|string de busca^2^|substituição^2^|<|<|
|26|Verificar não suportado|escopo^1^|padrão^3, 6^|<|1, 2, 3|
|27|XML para JSON|<|<|<|0, 1, 2, 3|
|28|Valor SNMP walk|OID^2^|Formato:<br>0 - Inalterado<br>1 - UTF-8 de Hex-STRING<br>2 - MAC de Hex-STRING<br>3 - Inteiro de BITS|<|0, 1, 2, 3|
|29|SNMP walk para JSON^10^|Nome do campo^2^|Prefixo OID^2^|Formato:<br>0 - Inalterado<br>1 - UTF-8 de Hex-STRING<br>2 - MAC de Hex-STRING<br>3 - Inteiro de BITS|0, 1, 2, 3|
|30|Valor SNMP get|Formato:<br>1 - UTF-8 de Hex-STRING<br>2 - MAC de Hex-STRING<br>3 - Inteiro de BITS|<|<|0, 1, 2, 3|

^1^ número inteiro ou de ponto flutuante<br>
^2^ string<br>
^3^ expressão regular<br>
^4^ JSONPath ou XML XPath<br>
^5^ número inteiro positivo (com suporte a sufixos de tempo, por exemplo, 30s, 1m, 2h, 1d)<br>
^6^ macro de usuário, macro LLD<br>
^7^ padrão Prometheus seguindo a sintaxe:
`<nome da métrica>{<nome do rótulo>="<valor do rótulo>", ...} == <valor>`. Cada
componente do padrão Prometheus (métrica, nome do rótulo, valor do rótulo e valor da métrica) pode ser macro de usuário ou macro LLD.<br>
^8^ saída Prometheus seguindo a sintaxe: `<nome do rótulo>` (pode ser uma macro de usuário ou uma macro LLD) se `label` for selecionado como o
segundo parâmetro.<br>
^9^ Uma das funções de agregação: `sum`, `min`, `max`, `avg`, `count` se `function` for selecionado como o segundo
parâmetro.<br>
^10^ Suporta vários registros "Nome do campo,Prefixo OID,Formato" delimitados por um caractere de nova linha.

[comment]: # ({/a1f4af37-ad34a8b2})
