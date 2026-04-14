[comment]: # aside: 1

[comment]: # ({3bf923db-c5a9e121})
# Objeto de regra de LLD

Os seguintes objetos estão diretamente relacionados à API `discoveryrule`.

[comment]: # ({/3bf923db-c5a9e121})

[comment]: # ({0268e8c8-c17fa830})
### Regra de LLD

O objeto de regra de descoberta de baixo nível possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|itemid|ID|ID da regra de LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|delay|string|Intervalo de atualização da regra de LLD.<br><br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m, 2h, 1d) e, opcionalmente, um ou mais [intervalos personalizados](/manual/config/items/item/custom_intervals), todos separados por ponto e vírgula. Os intervalos personalizados podem ser uma mistura de intervalos flexíveis e de agendamento.<br><br>Aceita macros de usuário. Se usado, o valor deve ser uma única macro. Múltiplas macros ou macros misturadas com texto não são suportadas. Intervalos flexíveis podem ser escritos como duas macros separadas por uma barra (por exemplo, `{$FLEX_INTERVAL}/{$FLEX_PERIOD}`).<br><br>Exemplo:<br>`1h;wd1-5h9-18;{$Macro1}/1-7,00:00-24:00;0/6-7,12:00-24:00;{$Macro2}/{$Macro3}`<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Zabbix agent" (0), "Simple check" (3), "Zabbix internal" (5), "External check" (10), "Database monitor" (11), "IPMI agent" (12), "SSH agent" (13), "TELNET agent" (14), "JMX agent" (16), "HTTP agent" (19), "SNMP agent" (20), "Script" (21), "Browser" (22), ou se `type` for definido como "Zabbix agent (active)" (7) e `key_` não contiver "mqtt.get"|
|hostid|ID|ID do host ao qual a regra de LLD pertence.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|interfaceid|ID|ID da interface do host da regra de LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se a regra de LLD pertencer ao host e `type` for definido como "Zabbix agent", "IPMI agent", "JMX agent" ou "SNMP agent"<br>- *suportado* se a regra de LLD pertencer ao host e `type` for definido como "Simple check", "External check", "SSH agent", "TELNET agent" ou "HTTP agent"|
|key\_|string|Chave da regra de LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|name|string|Nome da regra de LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|type|integer|Tipo da regra de LLD.<br><br>Valores possíveis:<br>0 - Zabbix agent;<br>2 - Zabbix trapper;<br>3 - Simple check;<br>5 - Zabbix internal;<br>7 - Zabbix agent (active);<br>10 - External check;<br>11 - Database monitor;<br>12 - IPMI agent;<br>13 - SSH agent;<br>14 - TELNET agent;<br>16 - JMX agent;<br>18 - Dependent item;<br>19 - HTTP agent;<br>20 - SNMP agent;<br>21 - Script;<br>22 - Browser.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|url|string|String de URL.<br>Suporta macros de usuário, {HOST.IP}, {HOST.CONN}, {HOST.DNS}, {HOST.HOST}, {HOST.NAME}, {ITEM.ID}, {ITEM.KEY}.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|allow\_traps|integer|Permitir popular valor de forma semelhante ao item trapper.<br><br>Valores possíveis:<br>0 - *(padrão)* Não permitir aceitar dados recebidos;<br>1 - Permitir aceitar dados recebidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"|
|authtype|integer|Método de autenticação.<br><br>Valores possíveis se `type` for definido como "SSH agent":<br>0 - *(padrão)* senha;<br>1 - chave pública.<br><br>Valores possíveis se `type` for definido como "HTTP agent":<br>0 - *(padrão)* nenhum;<br>1 - básico;<br>2 - NTLM;<br>3 - Kerberos;<br>4 - Digest.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "SSH agent" ou "HTTP agent"<br>- *somente leitura* para objetos herdados (se `type` for definido como "HTTP agent")|
|description|string|Descrição da regra de LLD.|
|error|string|Texto de erro se houver problemas ao atualizar o valor da regra de LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|follow\_redirects|integer|Seguir redirecionamentos de resposta ao coletar dados.<br><br>Valores possíveis:<br>0 - Não seguir redirecionamentos;<br>1 - *(padrão)* Seguir redirecionamentos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|headers|array|Array de [cabeçalhos](#http-header) que serão enviados ao executar uma requisição HTTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|http\_proxy|string|String de conexão do proxy HTTP(S).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|ipmi\_sensor|string|Sensor IPMI.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "IPMI agent" e `key_` não for definido como "ipmi.get"<br>- *suportado* se `type` for definido como "IPMI agent"<br>- *somente leitura* para objetos herdados|
|jmx\_endpoint|string|String de conexão personalizada do JMX agent.<br><br>Padrão: service:jmx:rmi:///jndi/rmi://{HOST.CONN}:{HOST.PORT}/jmxrmi<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "JMX agent"|
|lifetime|string|Período de tempo após o qual os itens que não são mais descobertos serão excluídos. Aceita segundos, unidade de tempo com sufixo ou uma macro de usuário.<br><br>Padrão: `7d`.|
|lifetime\_type|integer|Cenário para excluir recursos de LLD perdidos.<br><br>Valores possíveis:<br>0 - *(padrão)* Excluir após atingir o limite de tempo de vida;<br>1 - Não excluir;<br>2 - Excluir imediatamente.|
|enabled\_lifetime|string|Período de tempo após o qual os itens que não são mais descobertos serão desabilitados. Aceita segundos, unidade de tempo com sufixo ou uma macro de usuário.<br><br>Padrão: `0`.|
|enabled\_lifetime\_type|integer|Cenário para desabilitar recursos de LLD perdidos.<br><br>Valores possíveis:<br>0 - Desabilitar após atingir o limite de tempo de vida;<br>1 - Não desabilitar;<br>2 - *(padrão)* Desabilitar imediatamente.|
|master\_itemid|ID|ID do item mestre.<br>É permitida recursão de até 3 itens dependentes e o número máximo de itens dependentes igual a 999.<br>A regra de descoberta não pode ser item mestre para outra regra de descoberta.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Dependent item"<br>- *somente leitura* para objetos herdados|
|output\_format|integer|Se a resposta deve ser convertida para JSON.<br><br>Valores possíveis:<br>0 - *(padrão)* Armazenar bruto;<br>1 - Converter para JSON.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|params|string|Parâmetros adicionais dependendo do tipo da regra de LLD:<br>- script executado para regras de LLD SSH e Telnet;<br>- consulta SQL para regras de LLD de monitoramento de banco de dados;<br>- fórmula para regras de LLD calculadas;<br>- o script para regras de LLD de script e browser.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Database monitor", "SSH agent", "TELNET agent", "Script" ou "Browser"<br>- *somente leitura* para objetos herdados (se `type` for definido como "Script" ou "Browser")|
|parameters|object/array|Parâmetros adicionais se `type` for definido como "Script" ou "Browser".<br>Array de objetos com propriedades `name` e `value`, onde `name` deve ser único.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "Script" ou "Browser"<br>- *somente leitura* para objetos herdados|
|password|string|Senha para autenticação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "JMX agent" e `username` for definido<br>- *suportado* se `type` for definido como "Simple check", "Database monitor", "SSH agent", "TELNET agent" ou "HTTP agent"<br>- *somente leitura* para objetos herdados (se `type` for definido como "HTTP agent")|
|post\_type|integer|Tipo de corpo de dados postados armazenados na propriedade `posts`.<br><br>Valores possíveis:<br>0 - *(padrão)* Dados brutos;<br>2 - Dados JSON;<br>3 - Dados XML.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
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
|state|integer|Estado da regra de LLD.<br><br>Valores possíveis:<br>0 - *(padrão)* normal;<br>1 - não suportado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|status|integer|Status da regra de LLD.<br><br>Valores possíveis:<br>0 - *(padrão)* regra de LLD habilitada;<br>1 - regra de LLD desabilitada.|
|status\_codes|string|Intervalos de códigos de status HTTP necessários, separados por vírgulas. Também suporta macros de usuário como parte da lista separada por vírgulas.<br><br>Exemplo: 200,200-{$M},{$M},200-400<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|templateid|ID|ID da regra de LLD da template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|timeout|string|Tempo limite da requisição de coleta de dados do item.<br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m). Também aceita macros de usuário.<br><br>Faixa de valores possíveis: 1-600s.<br><br>Padrão: "" - usar configurações do proxy/globais.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "Zabbix agent" (0), "Simple check" (3) e `key_` não começar com "`vmware.`" e "`icmpping`", "Zabbix agent (active)" (7), "External check" (10), "Database monitor" (11), "SSH agent" (13), "TELNET agent" (14), "HTTP agent" (19), "SNMP agent" (20) e `snmp_oid` começar com "`walk[`" ou "`get[`", "Script" (21), "Browser" (22)<br>- *somente leitura* para objetos herdados|
|trapper\_hosts|string|Hosts permitidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "Zabbix trapper", ou se `type` for definido como "HTTP agent" e `allow_traps` for definido como "Allow to accept incoming data"|
|username|string|Nome de usuário para autenticação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "SSH agent", "TELNET agent", ou se `type` for definido como "JMX agent" e `password` for definido<br>- *suportado* se `type` for definido como "Simple check", "Database monitor" ou "HTTP agent"<br>- *somente leitura* para objetos herdados (se `type` for definido como "HTTP agent")|
|uuid|string|Identificador único universal, usado para vincular regras de LLD importadas às já existentes. Gerado automaticamente, se não fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se a regra de LLD pertencer a uma template|
|verify\_host|integer|Se deve validar que o nome do host para a conexão corresponde ao do certificado do host.<br><br>Valores possíveis:<br>0 - *(padrão)* Não validar;<br>1 - Validar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|
|verify\_peer|integer|Se deve validar que o certificado do host é autêntico.<br><br>Valores possíveis:<br>0 - *(padrão)* Não validar;<br>1 - Validar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `type` for definido como "HTTP agent"<br>- *somente leitura* para objetos herdados|

[comment]: # ({/0268e8c8-c17fa830})

[comment]: # ({ab5307fa-b531b70b})
#### Cabeçalho HTTP

O objeto header possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--------|---------------------------------------------------|-----------|
|name|string|Nome do cabeçalho HTTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do cabeçalho.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/ab5307fa-b531b70b})

[comment]: # ({5b4177f3-ab8034d8})
#### Campo de consulta HTTP

O objeto de campo de consulta define um nome e valor que é usado para especificar um parâmetro de URL.
Ele possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--------|---------------------------------------------------|-----------|
|name|string|Nome do parâmetro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor do parâmetro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/5b4177f3-ab8034d8})

[comment]: # ({7bfc5ecb-b0412737})
### Filtro de regra LLD

O objeto de filtro de regra LLD define um conjunto de condições que podem ser usadas
para filtrar objetos descobertos. Ele possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|conditions|object/array|Conjunto de [condições de filtro](#lld-rule-filter-condition) a serem usadas para filtrar resultados. As condições serão classificadas na ordem de sua colocação na fórmula.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|evaltype|integer|[Método de avaliação](/manual/discovery/low_level_discovery#filter) da condição de filtro.<br><br>Valores possíveis:<br>0 - E/OU;<br>1 - E;<br>2 - OU;<br>3 - Expressão personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|eval\_formula|string|Expressão gerada que será usada para avaliar as condições do filtro. A expressão contém IDs que referenciam condições de filtro específicas pelo seu `formulaid`. O valor de `eval_formula` é igual ao valor de `formula` para filtros com uma expressão personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|formula|string|Expressão definida pelo usuário a ser usada para avaliar as condições de filtros com uma expressão personalizada. A expressão deve conter IDs que referenciem condições de filtro específicas pelo seu `formulaid`. Os IDs usados na expressão devem corresponder exatamente aos definidos nas condições do filtro: nenhuma condição pode permanecer não utilizada ou omitida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `evaltype` estiver definido como "expressão personalizada"|

[comment]: # ({/7bfc5ecb-b0412737})

[comment]: # ({d0e9011a-be83ef5c})
#### Condição de filtro da regra LLD

O objeto de condição de filtro da regra LLD define uma verificação separada a ser realizada no valor de uma macro LLD. Ele possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|macro|string|Macro LLD para realizar a verificação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor a ser comparado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operator` estiver definido como "corresponde à expressão regular" ou "não corresponde à expressão regular"|
|formulaid|string|ID exclusivo arbitrário usado para referenciar a condição a partir de uma expressão personalizada. Só pode conter letras maiúsculas. O ID deve ser definido pelo usuário ao modificar as condições do filtro, mas será gerado novamente ao solicitá-las posteriormente.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `evaltype` do [objeto de filtro da regra LLD](#lld-rule-filter) estiver definido como "expressão personalizada"|
|operator|integer|Operador da condição.<br><br>Valores possíveis:<br>8 - *(padrão)* corresponde à expressão regular;<br>9 - não corresponde à expressão regular;<br>12 - existe;<br>13 - não existe.|

::: notetip
Para entender melhor como usar filtros com vários
tipos de expressões, consulte exemplos nas páginas dos métodos
[discoveryrule.get](get#retrieving-filter-conditions) e
[discoveryrule.create](create#using-a-custom-expression-filter).
:::

[comment]: # ({/d0e9011a-be83ef5c})

[comment]: # ({99ea4653-4a2b52b9})
### Caminho da macro LLD

O caminho da macro LLD possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|lld\_macro|string|Macro LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|path|string|Seletor para o valor que será atribuído à macro correspondente.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/99ea4653-4a2b52b9})

[comment]: # ({0769e0f5-14dc55c1})
### Pré-processamento de regra LLD

O objeto de pré-processamento de regra LLD possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|type|integer|O tipo de opção de pré-processamento.<br><br>Valores possíveis:<br>5 - Expressão regular;<br>11 - XML XPath;<br>12 - JSONPath;<br>14 - Corresponde à expressão regular;<br>15 - Não corresponde à expressão regular;<br>16 - Verificar erro em JSON;<br>17 - Verificar erro em XML;<br>20 - Descartar inalterado com heartbeat;<br>21 - JavaScript;<br>23 - Prometheus para JSON;<br>24 - CSV para JSON;<br>25 - Substituir;<br>27 - XML para JSON;<br>28 - Valor SNMP walk;<br>29 - SNMP walk para JSON;<br>30 - Valor SNMP get.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|params|string|Parâmetros adicionais usados pela opção de pré-processamento. Vários parâmetros são separados pelo caractere de nova linha (\\n).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Expressão regular" (5), "XML XPath" (11), "JSONPath" (12), "Corresponde à expressão regular" (14), "Não corresponde à expressão regular" (15), "Verificar erro em JSON" (16), "Verificar erro em XML" (17), "Descartar inalterado com heartbeat" (20), "JavaScript" (21), "Prometheus para JSON" (23), "CSV para JSON" (24), "Substituir" (25), "Valor SNMP walk" (28), "SNMP walk para JSON" (29) ou "Valor SNMP get" (30)|
|error\_handler|integer|Tipo de ação usada em caso de falha na etapa de pré-processamento.<br><br>Valores possíveis:<br>0 - Mensagem de erro definida pelo Zabbix server;<br>1 - Descartar valor;<br>2 - Definir valor personalizado;<br>3 - Definir mensagem de erro personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "Expressão regular" (5), "XML XPath" (11), "JSONPath" (12), "Corresponde à expressão regular" (14), "Não corresponde à expressão regular" (15), "Verificar erro em JSON" (16), "Verificar erro em XML" (17), "Prometheus para JSON" (23), "CSV para JSON" (24), "XML para JSON" (27), "Valor SNMP walk" (28), "SNMP walk para JSON" (29) ou "Valor SNMP get" (30)|
|error\_handler\_params|string|Parâmetros do manipulador de erro.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `error_handler` for definido como "Definir valor personalizado" ou "Definir mensagem de erro personalizada"|

Os seguintes parâmetros e manipuladores de erro são suportados para cada tipo de pré-processamento.

|Tipo de pré-processamento|Nome|Parâmetro 1|Parâmetro 2|Parâmetro 3|Manipuladores de erro suportados|
|------------------|----|-----------|-----------|-----------|------------------------|
|5|Expressão regular|padrão^1^|saída^2^|<|0, 1, 2, 3|
|11|XML XPath|caminho^3^|<|<|0, 1, 2, 3|
|12|JSONPath|caminho^3^|<|<|0, 1, 2, 3|
|14|Corresponde à expressão regular|padrão^1^|<|<|0, 1, 2, 3|
|15|Não corresponde à expressão regular|padrão^1^|<|<|0, 1, 2, 3|
|16|Verificar erro em JSON|caminho^3^|<|<|0, 1, 2, 3|
|17|Verificar erro em XML|caminho^3^|<|<|0, 1, 2, 3|
|20|Descartar inalterado com heartbeat|segundos^4, 5^|<|<|<|
|21|JavaScript|script^2^|<|<|<|
|23|Prometheus para JSON|padrão^5, 6^|<|<|0, 1, 2, 3|
|24|CSV para JSON|caractere^2^|caractere^2^|0,1|0, 1, 2, 3|
|25|Substituir|string de busca^2^|substituição^2^|<|<|
|27|XML para JSON|<|<|<|0, 1, 2, 3|
|28|Valor SNMP walk|OID^2^|Formato:<br>0 - Inalterado<br>1 - UTF-8 de Hex-STRING<br>2 - MAC de Hex-STRING<br>3 - Inteiro de BITS|<|0, 1, 2, 3|
|29|SNMP walk para JSON^7^|Nome do campo^2^|Prefixo OID^2^|Formato:<br>0 - Inalterado<br>1 - UTF-8 de Hex-STRING<br>2 - MAC de Hex-STRING<br>3 - Inteiro de BITS|0, 1, 2, 3|
|30|Valor SNMP get|Formato:<br>1 - UTF-8 de Hex-STRING<br>2 - MAC de Hex-STRING<br>3 - Inteiro de BITS|<|<|0, 1, 2, 3|

^1^ expressão regular<br>
^2^ string<br>
^3^ JSONPath ou XML XPath<br>
^4^ inteiro positivo (com suporte a sufixos de tempo, por exemplo, 30s, 1m, 2h, 1d)<br>
^5^ macro de usuário<br>
^6^ padrão Prometheus seguindo a sintaxe:
`<nome da métrica>{<nome do rótulo>="<valor do rótulo>", ...} == <valor>`. Cada componente do padrão Prometheus (métrica, nome do rótulo, valor do rótulo e valor da métrica) pode ser macro de usuário.<br>
^7^ Suporta vários registros "Nome do campo,Prefixo OID,Formato" delimitados por um caractere de nova linha.

[comment]: # ({/0769e0f5-14dc55c1})

[comment]: # ({f2f34ac6-2f32e5f0})
### Substituições de regras de LLD

O objeto de substituições de regras de LLD define um conjunto de regras (filtros,
condições e operações) que são usadas para substituir propriedades de
diferentes objetos de protótipo. Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|name|string|Nome único da substituição.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|step|integer|Número de ordem único da substituição.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|stop|integer|Parar o processamento das próximas substituições se corresponder.<br><br>Valores possíveis:<br>0 - *(padrão)* não para o processamento das substituições;<br>1 - para o processamento das substituições se o filtro corresponder.|
|filter|object|Filtro de substituição.|
|operations|object/array|Operações de substituição.|

[comment]: # ({/f2f34ac6-2f32e5f0})

[comment]: # ({67737988-573b52c4})
#### Filtro de substituição da regra LLD

O objeto de filtro de substituição da regra LLD define um conjunto de condições que, se corresponderem ao objeto descoberto, a substituição é aplicada. Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|conditions|object/array|Conjunto de [condições de filtro de substituição](#lld-rule-override-filter-condition) a serem usadas para corresponder aos objetos descobertos. As condições serão classificadas na ordem de sua colocação na fórmula.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|evaltype|integer|Método de [avaliação da condição do filtro de substituição](/manual/discovery/low_level_discovery#override).<br><br>Valores possíveis:<br>0 - E/Ou;<br>1 - E;<br>2 - Ou;<br>3 - Expressão personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|eval\_formula|string|Expressão gerada que será usada para avaliar as condições do filtro de substituição. A expressão contém IDs que referenciam condições específicas do filtro de substituição pelo seu `formulaid`. O valor de `eval_formula` é igual ao valor de `formula` para filtros com uma expressão personalizada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|formula|string|Expressão definida pelo usuário a ser usada para avaliar as condições dos filtros de substituição com uma expressão personalizada. A expressão deve conter IDs que referenciem condições específicas do filtro de substituição pelo seu `formulaid`. Os IDs usados na expressão devem corresponder exatamente aos definidos nas condições do filtro de substituição: nenhuma condição pode permanecer não utilizada ou omitida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `evaltype` estiver definido como "expressão personalizada"|

[comment]: # ({/67737988-573b52c4})

[comment]: # ({a2dc636e-e47f6c6a})
##### Condição de filtro de substituição de regra LLD

O objeto de condição de filtro de substituição de regra LLD define uma verificação separada
a ser realizada no valor de uma macro LLD. Possui as seguintes
propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|macro|string|Macro LLD para realizar a verificação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor para comparar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `operator` estiver definido como "corresponde à expressão regular" ou "não corresponde à expressão regular"|
|formulaid|string|ID exclusivo arbitrário usado para referenciar a condição a partir de uma expressão personalizada. Só pode conter letras maiúsculas. O ID deve ser definido pelo usuário ao modificar as condições do filtro, mas será gerado novamente ao solicitá-las posteriormente.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `evaltype` do [objeto de filtro de substituição de regra LLD](#lld-rule-override-filter) estiver definido como "expressão personalizada"|
|operator|integer|Operador de condição.<br><br>Valores possíveis:<br>8 - *(padrão)* corresponde à expressão regular;<br>9 - não corresponde à expressão regular;<br>12 - existe;<br>13 - não existe.|

[comment]: # ({/a2dc636e-e47f6c6a})

[comment]: # ({334e5e5e-e7b08f3c})
#### Operação de substituição de regra LLD

A operação de substituição de regra LLD é uma combinação de condições e ações
a serem realizadas no objeto protótipo. Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|operationobject|integer|Tipo de objeto descoberto para realizar a ação.<br><br>Valores possíveis:<br>0 - Protótipo de item;<br>1 - Protótipo de trigger;<br>2 - Protótipo de gráfico;<br>3 - Protótipo de host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|operator|integer|[Operador](/manual/discovery/low_level_discovery#override) da condição de substituição.<br><br>Valores possíveis:<br>0 - *(padrão)* igual;<br>1 - diferente;<br>2 - contém;<br>3 - não contém;<br>8 - corresponde;<br>9 - não corresponde.|
|value|string|Padrão para corresponder ao nome do protótipo de item, trigger, gráfico ou host, dependendo do objeto selecionado.|
|opstatus|object|Objeto de status da operação de substituição para objetos protótipo de item, trigger e host.|
|opdiscover|object|Objeto de status de descoberta da operação de substituição (todos os tipos de objeto).|
|opperiod|object|Objeto de período da operação de substituição (intervalo de atualização) para objeto protótipo de item.|
|ophistory|object|Objeto de histórico da operação de substituição para objeto protótipo de item.|
|optrends|object|Objeto de tendências da operação de substituição para objeto protótipo de item.|
|opseverity|object|Objeto de severidade da operação de substituição para objeto protótipo de trigger.|
|optag|object/array|Objeto de tag da operação de substituição para objetos protótipo de trigger e host.|
|optemplate|object/array|Objeto de template da operação de substituição para objeto protótipo de host.|
|opinventory|object|Objeto de inventário da operação de substituição para objeto protótipo de host.|

[comment]: # ({/334e5e5e-e7b08f3c})

[comment]: # ({3d3c516a-52d3b579})
##### Status da operação de substituição da regra LLD

Status da operação de substituição da regra LLD que é definida para o objeto descoberto. Ele
possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|status|integer|Substitui o status para o objeto selecionado.<br><br>Valores possíveis:<br>0 - Criar habilitado;<br>1 - Criar desabilitado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/3d3c516a-52d3b579})

[comment]: # ({9cdd5143-ff620350})
##### Operação de descoberta de substituição de regra LLD

Status de descoberta da operação de substituição de regra LLD que é definido para o objeto descoberto. Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|discover|integer|Substitui o status de descoberta para o objeto selecionado.<br><br>Valores possíveis:<br>0 - Sim, continue descobrindo os objetos;<br>1 - Não, novos objetos não serão descobertos e os existentes serão marcados como perdidos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/9cdd5143-ff620350})

[comment]: # ({b3bef187-6e469c1b})
##### Período de operação de substituição da regra LLD

O período de operação de substituição da regra LLD é um valor de intervalo de atualização que é definido para o item descoberto.
Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|delay|string|Substitui o intervalo de atualização do protótipo de item.<br><br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m, 2h, 1d) e, opcionalmente, um ou mais [intervalos personalizados](/manual/config/items/item/custom_intervals), todos separados por ponto e vírgula. Os intervalos personalizados podem ser uma mistura de intervalos flexíveis e de agendamento.<br><br>Aceita macros de usuário ou macros LLD. Se usadas, o valor deve ser uma única macro. Múltiplas macros ou macros misturadas com texto não são suportadas. Intervalos flexíveis podem ser escritos como duas macros separadas por uma barra (por exemplo, `{$FLEX_INTERVAL}/{$FLEX_PERIOD}`).<br><br>Exemplo:<br>`1h;wd1-5h9-18;{$Macro1}/1-7,00:00-24:00;0/6-7,12:00-24:00;{$Macro2}/{$Macro3}`<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/b3bef187-6e469c1b})

[comment]: # ({28d8eca2-ff97489f})
##### Histórico de operação de substituição de regra LLD

Valor do histórico de operação de substituição de regra LLD que é definido para o item descoberto.
Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|history|string|Substitui o histórico do protótipo de item, que é uma unidade de tempo de quanto tempo os dados do histórico devem ser armazenados. Também aceita macro de usuário e macro LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/28d8eca2-ff97489f})

[comment]: # ({a1ea1935-10b52601})
##### Tendências de operação de substituição de regra LLD

Valor de tendências de operação de substituição de regra LLD que é definido para o item descoberto.
Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|trends|string|Substitui as tendências do protótipo de item, que é uma unidade de tempo de quanto tempo os dados de tendências devem ser armazenados. Também aceita macro de usuário e macro LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/a1ea1935-10b52601})

[comment]: # ({e551a258-991f3bdc})
##### Gravidade da operação de substituição da regra LLD

Valor de gravidade da operação de substituição da regra LLD que é definido para o trigger descoberto. Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|severity|integer|Substitui a gravidade do protótipo de trigger.<br><br>Valores possíveis:<br>0 - *(padrão)* não classificado;<br>1 - informação;<br>2 - aviso;<br>3 - média;<br>4 - alta;<br>5 - desastre.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/e551a258-991f3bdc})

[comment]: # ({71613716-0693b8f3})
##### Tag de operação de substituição de regra de LLD

O objeto de tag de operação de substituição de regra de LLD contém o nome e o valor da tag que são definidos para o objeto descoberto. Ele possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Novo nome da tag.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Novo valor da tag.|

[comment]: # ({/71613716-0693b8f3})

[comment]: # ({0e075e84-5eebc05a})
##### Template de operação de sobrescrição de regra LLD

Objeto de template de operação de sobrescrição de regra LLD que está vinculado ao host descoberto. Ele possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|templateid|ID|Substitui o template dos templates vinculados ao protótipo de host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/0e075e84-5eebc05a})

[comment]: # ({e26c68ed-9c5cc3d1})
##### Inventário de operação de substituição de regra LLD

Valor do modo de inventário da operação de substituição da regra LLD que é definido para o host descoberto. Possui as seguintes propriedades:

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|inventory\_mode|integer|Substitui o modo de inventário do protótipo de host.<br><br>Valores possíveis:<br>-1 - desabilitado;<br>0 - *(padrão)* manual;<br>1 - automático.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/e26c68ed-9c5cc3d1})
