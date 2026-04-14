[comment]: # ({d428738a-d428738a})
# 2 Macros de usuário suportadas por local

[comment]: # ({/d428738a-d428738a})

[comment]: # ({0586ac4e-f0afb8e0})
#### Visão geral

Esta seção contém uma lista de locais onde macros [definíveis pelo usuário](/manual/config/macros/user_macros) são suportadas.

::: noteclassic
Apenas macros de usuário em nível global são suportadas para *Ações*, *Descoberta de rede*, *Proxies* e todos os locais listados na seção *Outros locais* desta página.
Nos locais mencionados, macros em nível de host e em nível de template não serão resolvidas.
:::

::: noteclassic
Para personalizar valores de macros (por exemplo, encurtar ou extrair substrings específicas), você pode usar [funções de macro](/manual/config/macros/macro_functions).
:::

[comment]: # ({/0586ac4e-f0afb8e0})

[comment]: # ({bb611c5d-7cb4c86b})
#### Ações

Em [ações](/manual/config/notifications/action), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Notificações e comandos baseados em trigger|<|sim|
|Notificações internas baseadas em trigger|<|sim|
|Notificações de atualização de problema|<|sim|
|Notificações e comandos baseados em serviço|<|sim|
|Notificações de atualização de serviço|<|sim|
|Condição de período de tempo|<|não|
|*Operações*|<|<|
| |Duração padrão do passo da operação|não|
|^|Duração do passo|não|

[comment]: # ({/bb611c5d-7cb4c86b})

[comment]: # ({9d1364cf-f30645e0})
#### Hosts/protótipos de host

Na configuração de um [host](/manual/config/hosts/host) e de um [protótipo de host](/manual/vm_monitoring/example#create-a-host-prototype), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|IP/DNS da interface|<|apenas DNS|
|Porta da interface|<|não|
|*SNMP v1, v2*|<|<|
| |Comunidade SNMP|sim|
|*SNMP v3*|<|<|
| |Nome do contexto|sim|
|^|Nome de segurança|sim|
|^|Senha de autenticação|sim|
|^|Senha de privacidade|sim|
|*IPMI*|<|<|
| |Nome de usuário|sim|
|^|Senha|sim|
|*Tags*^[2](supported_by_location_user#footnotes)^|<|<|
| |Nomes das tags|sim|
|^|Valores das tags|sim|

[comment]: # ({/9d1364cf-f30645e0})

[comment]: # ({7be6d794-d51563d6})
#### Items / protótipos de item

Em uma configuração de [item](/manual/config/items/item) ou de [protótipo de item](/manual/discovery/low_level_discovery/item_prototypes), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Nome do item|<|sim|
|Parâmetros da chave do item|<|sim|
|Intervalo de atualização|<|não|
|Intervalos personalizados|<|não|
|Timeout (disponível para tipos de item [suportados](/manual/web_interface/frontend_sections/administration/general#timeouts))|<|não|
|Armazenar até (para histórico e tendências)|<|não|
|Descrição|<|sim|
|*Item calculado/agregado*|<|<|
| |Fórmula (constantes de expressão e parâmetros de função; parâmetros da chave do item; (*apenas item agregado*) condições de filtro (nome do grupo de hosts e nome da tag))|sim|
|*Monitor de banco de dados*|<|<|
| |Nome de usuário|sim|
|^|Senha|sim|
|^|Consulta SQL|sim|
|*HTTP agent*|<|<|
| |URL^[3](supported_by_location_user#footnotes)^|sim|
|^|Campos de consulta|sim|
|^|Corpo da requisição|sim|
|^|Cabeçalhos (nomes e valores)|sim|
|^|Códigos de status necessários|sim|
|^|Proxy HTTP|sim|
|^|Nome de usuário de autenticação HTTP|sim|
|^|Senha de autenticação HTTP|sim|
|^|Arquivo de certificado SSL|sim|
|^|Arquivo de chave SSL|sim|
|^|Senha da chave SSL|sim|
|^|Hosts permitidos|sim|
|*JMX agent*|<|<|
| |Endpoint JMX|sim|
|*Item de script*|<|<|
| |Nomes e valores dos parâmetros|sim|
|*Item de navegador*|<|<|
| |Nomes e valores dos parâmetros|sim|
|*SNMP agent*|<|<|
| |OID SNMP|sim|
|*SSH agent*|<|<|
| |Nome de usuário|sim|
|^|Arquivo de chave pública|sim|
|^|Arquivo de chave privada|sim|
|^|Senha|sim|
|^|Script|sim|
|*TELNET agent*|<|<|
| |Nome de usuário|sim|
|^|Senha|sim|
|^|Script|sim|
|*Zabbix trapper*|<|<|
| |Hosts permitidos|sim|
|*Tags*^[2](supported_by_location_user#footnotes)^|<|<|
| |Nomes das tags|sim|
|^|Valores das tags|sim|
|*Etapas de pré-processamento*|<|<|
| |Parâmetros (incluindo scripts personalizados)|sim|
| |Parâmetros personalizados de tratamento de erro (*Definir valor para* e campos *Definir erro para*)|sim|

[comment]: # ({/7be6d794-d51563d6})

[comment]: # ({2e0d1dad-747bd0ca})
#### Descoberta de baixo nível

Em uma [regra de descoberta de baixo nível](/manual/discovery/low_level_discovery#configuring_low-level_discovery),
macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Parâmetros da chave|<|sim|
|Intervalo de atualização|<|não|
|Intervalo personalizado|<|não|
|Timeout (disponível para [tipos de item suportados](/manual/web_interface/frontend_sections/administration/general#timeouts))|<|não|
|Excluir recursos perdidos|<|não|
|Desabilitar recursos perdidos|<|não|
|Descrição|<|sim|
|*SNMP agent*|<|<|
| |SNMP OID|sim|
|*SSH agent*|<|<|
| |Nome de usuário|sim|
|^|Arquivo de chave pública|sim|
|^|Arquivo de chave privada|sim|
|^|Senha|sim|
|^|Script|sim|
|*TELNET agent*|<|<|
| |Nome de usuário|sim|
|^|Senha|sim|
|^|Script|sim|
|*Zabbix trapper*|<|<|
| |Hosts permitidos|sim|
|*Database monitor*|<|<|
| |Nome de usuário|sim|
|^|Senha|sim|
|^|Consulta SQL|sim|
|*JMX agent*|<|<|
| |JMX endpoint|sim|
|*HTTP agent*|<|<|
| |URL^[3](supported_by_location_user#footnotes)^|sim|
|^|Campos de consulta|sim|
|^|Corpo da requisição|sim|
|^|Cabeçalhos (nomes e valores)|sim|
|^|Códigos de status necessários|sim|
|^|Nome de usuário de autenticação HTTP|sim|
|^|Senha de autenticação HTTP|sim|
|*Filtros*|<|<|
| |Expressão regular|sim|
|*Substituições*|<|<|
| |Filtros: expressão regular|sim|
|^|Operações: intervalo de atualização (para protótipos de item)|não|
|^|Operações: período de armazenamento do histórico (para protótipos de item)|não|
|^|Operações: período de armazenamento de tendências (para protótipos de item)|não|

[comment]: # ({/2e0d1dad-747bd0ca})

[comment]: # ({7c6ab06a-95f2f372})
#### Descoberta de rede

Em uma [regra de descoberta de rede](/manual/discovery/network_discovery/rule),
macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Intervalo de atualização|<|não|
|*SNMP v1, v2*|<|<|
| |Comunidade SNMP|sim|
|^|OID SNMP|sim|
|*SNMP v3*|<|<|
| |Nome do contexto|sim|
|^|Nome de segurança|sim|
|^|Senha de autenticação|sim|
|^|Senha de privacidade|sim|
|^|OID SNMP|sim|

[comment]: # ({/7c6ab06a-95f2f372})

[comment]: # ({3962fa7e-575d88fc})
#### Proxies

Em uma configuração de [proxy](/manual/distributed_monitoring/proxies#configuration), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|*Endereço para agents ativos > Porta* (se o proxy pertence a um grupo)|<|não|
|Endereço e porta da interface (para proxy passivo)|<|não|
|Timeouts para tipos de item|<|não|

[comment]: # ({/3962fa7e-575d88fc})

[comment]: # ({76ff2b0f-dbeb9eca})
#### Grupos de proxy

Em uma configuração de [grupo de proxy](/manual/distributed_monitoring/proxies/ha#configuring-a-proxy-group), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Período de failover|<|não|
|Número mínimo de proxies|<|não|

[comment]: # ({/76ff2b0f-dbeb9eca})

[comment]: # ({d5117b03-32b6aef1})
#### Templates

Em uma configuração de [template](/manual/config/templates/template), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|*Tags*^[2](supported_by_location_user#footnotes)^|<|<|
| |Nomes das tags|sim|
|^|Valores das tags|sim|

[comment]: # ({/d5117b03-32b6aef1})

[comment]: # ({0d27e496-c78b04ef})
#### Triggers

Em uma [trigger](/manual/config/triggers/trigger), macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/mistura com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Nome|<|sim|
|Dados operacionais|<|sim|
|Expressão (apenas em constantes e parâmetros de função; macros secretas não são suportadas)|<|sim|
|Tag para correspondência|<|sim|
|Nome da entrada do menu|<|sim|
|URL da entrada do menu^[3](supported_by_location_user#footnotes)^|<|sim|
|Descrição|<|sim|
|*Tags*^[2](supported_by_location_user#footnotes)^|<|<|
| |Nomes das tags|sim|
|^|Valores das tags|sim|

[comment]: # ({/0d27e496-c78b04ef})

[comment]: # ({423f6587-78f1f511})
#### Cenário web

Em uma configuração de [cenário web](/manual/web_monitoring), macros de usuário
podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/misturar com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Nome|<|sim|
|Intervalo de atualização|<|não|
|Agent|<|sim|
|Proxy HTTP|<|sim|
|Variáveis (apenas valores)|<|sim|
|Cabeçalhos (nomes e valores)|<|sim|
|*Etapas*|<|<|
| |Nome|sim|
|^|URL^[3](supported_by_location_user#footnotes)^|sim|
|^|Variáveis (apenas valores)|sim|
|^|Cabeçalhos (nomes e valores)|sim|
|^|Timeout|não|
|^|String obrigatória|sim|
|^|Códigos de status obrigatórios|não|
|*Autenticação*|<|<|
| |Usuário|sim|
|^|Senha|sim|
|^|Certificado SSL|sim|
|^|Arquivo de chave SSL|sim|
|^|Senha da chave SSL|sim|
|*Tags*^[2](supported_by_location_user#footnotes)^|<|<|
| |Nomes das tags|sim|
|^|Valores das tags|sim|

[comment]: # ({/423f6587-78f1f511})

[comment]: # ({1052c243-efe84e1d})
#### Outros locais

Além dos locais listados aqui, as macros de usuário podem ser usadas nos seguintes campos:

|Localização|<|Múltiplas macros/mistura com texto^[1](supported_by_location_user#footnotes)^|
|-|------------------------------|----------|
|Scripts globais (URL, script, SSH, Telnet, IPMI), incluindo texto de confirmação|<|sim|
|Webhooks|<|<|
| |Script JavaScript|não|
|^|Nome do parâmetro do script JavaScript|não|
|^|Valor do parâmetro do script JavaScript|sim|
|*Dashboards*|<|<|
| |Coluna do tipo de dado *Texto* no widget de dashboard *Top hosts*|sim|
|^|Parâmetro *Descrição* nos widgets de dashboard *Item value* e *Gauge*|sim|
|^|Parâmetro *Texto* do rótulo primário/secundário no widget de dashboard *Honeycomb*|sim|
|^|Parâmetro *URL*^[3](supported_by_location_user#footnotes)^ no widget de dashboard *URL*|sim|
|*Usuários → Usuários → Mídias*|<|<|
| |Quando ativo|não|
|*Administração → Geral → GUI*|<|<|
| |Horário de trabalho|não|
|*Administração → Geral → Timeouts*|<|<|
| |Timeouts para tipos de item|não|
|*Administração → Geral → Conectores*|<|<|
| |URL|sim|
|^|Nome de usuário|sim|
|^|Senha|sim|
|^|Bearer token|sim|
|^|Timeout|não|
|^|Proxy HTTP|sim|
|^|Arquivo de certificado SSL|sim|
|^|Arquivo de chave SSL|sim|
|^|Senha da chave SSL|sim|
|*Alertas → Tipos de mídia → Modelos de mensagem*|<|<|
| |Assunto|sim|
|^|Mensagem|sim|
|*Alertas → Tipos de mídia → Script*|<|<|
| |Parâmetros do script|sim|
|*Alertas → Tipos de mídia → Tipo de mídia*|<|<|
| |Campos *Nome de usuário* e *Senha* para o tipo de mídia *E-mail* (quando *Autenticação* está definida como "Nome de usuário e senha"; [macros secretas](/manual/config/macros/user_macros#configuration) recomendadas)|sim|

Para uma lista completa de todas as macros suportadas no Zabbix, consulte [macros suportadas](/manual/appendix/macros/supported_by_location).

[comment]: # ({/1052c243-efe84e1d})

[comment]: # ({3f947571-5a370e78})
##### Notas de rodapé

^**1**^ Se vários macros em um campo ou macros misturados com texto não forem suportados para o local, um único macro deve preencher todo o campo.

^**2**^ Macros usados em nomes e valores de tags são resolvidos apenas durante o processo de geração de eventos.

^**3**^ URLs que contêm um [macro secreto](/manual/config/macros/user_macros#configuration) não funcionarão, pois o macro nelas será resolvido como "\*\*\*\*\*\*".

[comment]: # ({/3f947571-5a370e78})
