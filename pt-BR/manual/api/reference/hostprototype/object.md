[comment]: # aside: 1

[comment]: # ({09bb4a4c-6e26e29b})
# Objeto de protótipo de host

Os seguintes objetos estão diretamente relacionados à API `hostprototype`.

[comment]: # ({/09bb4a4c-6e26e29b})

[comment]: # ({90fa3343-e69daa4d})
### Protótipo de host

O objeto protótipo de host possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|hostid|ID|ID do protótipo de host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|host|string|Nome técnico do protótipo de host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação<br>- *somente leitura* para objetos herdados|
|name|string|Nome visível do protótipo de host.<br><br>Padrão: valor da propriedade `host`.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura* para objetos herdados|
|status|integer|Status do protótipo de host.<br><br>Valores possíveis:<br>0 - *(padrão)* host monitorado;<br>1 - host não monitorado.|
|inventory\_mode|integer|Modo de preenchimento do inventário do host.<br><br>Valores possíveis:<br>-1 - *(padrão)* desabilitado;<br>0 - manual;<br>1 - automático.|
|templateid|ID|ID do protótipo de host do template pai.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|discover|integer|Status de descoberta do protótipo de host.<br><br>Valores possíveis:<br>0 - *(padrão)* novos hosts serão descobertos;<br>1 - novos hosts não serão descobertos e hosts existentes serão marcados como perdidos.|
|custom\_interfaces|integer|Fonte das [interfaces personalizadas](#custom-interface) para hosts criados pelo protótipo de host.<br><br>Valores possíveis:<br>0 - *(padrão)* herda interfaces do host pai;<br>1 - usa interfaces personalizadas dos protótipos de host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura* para objetos herdados|
|uuid|string|Identificador único universal, usado para vincular protótipos de host importados a já existentes. Gerado automaticamente, se não fornecido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o protótipo de host pertencer a um template|

[comment]: # ({/90fa3343-e69daa4d})

[comment]: # ({170d8a38-e3297546})
### Associação de grupo

O objeto de associação de grupo vincula um protótipo de host a um grupo de hosts.
Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupid|ID|ID do grupo de hosts.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|

[comment]: # ({/170d8a38-e3297546})

[comment]: # ({3e73aed7-dabb4716})
### Protótipo de grupo

O objeto de protótipo de grupo define um grupo que será criado para um host descoberto.
Ele possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|group_prototypeid|ID|ID do protótipo de grupo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|name|string|Nome do protótipo de grupo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|

[comment]: # ({/3e73aed7-dabb4716})

[comment]: # ({fbcc57c3-d42c6308})
### Tag de protótipo de host

O objeto de tag de protótipo de host possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tag|string|Nome da tag do protótipo de host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|value|string|Valor da tag do protótipo de host.|

[comment]: # ({/fbcc57c3-d42c6308})

[comment]: # ({e8938abd-ed8d8550})
### Interface personalizada

Interfaces personalizadas são suportadas se `custom_interfaces` do [objeto protótipo de host](#host-prototype) estiver definido como "usar interfaces personalizadas dos protótipos de host".
O objeto de interface personalizada possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|type|integer|Tipo de interface.<br><br>Valores possíveis:<br>1 - Agent;<br>2 - SNMP;<br>3 - IPMI;<br>4 - JMX.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|useip|integer|Se a conexão deve ser feita via IP.<br><br>Valores possíveis:<br>0 - conectar usando o nome DNS do host;<br>1 - conectar usando o endereço IP do host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|ip|string|Endereço IP usado pela interface.<br>Pode conter macros.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `useip` estiver definido como "conectar usando o endereço IP do host"|
|dns|string|Nome DNS usado pela interface.<br>Pode conter macros.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `useip` estiver definido como "conectar usando o nome DNS do host"|
|port|string|Número da porta usada pela interface.<br>Pode conter macros de usuário e LLD.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|main|integer|Se a interface é usada como padrão no host.<br>Apenas uma interface de cada tipo pode ser definida como padrão em um host.<br><br>Valores possíveis:<br>0 - não é padrão;<br>1 - padrão.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|details|object|Objeto adicional para [detalhes da interface personalizada](#custom-interface-details).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "SNMP"|

[comment]: # ({/e8938abd-ed8d8550})

[comment]: # ({9759a2a3-6ea1b012})
#### Detalhes da interface personalizada

O objeto de detalhes possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|version|integer|Versão da interface SNMP.<br><br>Valores possíveis:<br>1 - SNMPv1;<br>2 - SNMPv2c;<br>3 - SNMPv3.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|bulk|integer|Se deve usar requisições SNMP bulk.<br><br>Valores possíveis:<br>0 - não usar requisições bulk;<br>1 - *(padrão)* - usar requisições bulk.|
|community|string|Comunidade SNMP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `version` estiver definido como "SNMPv1" ou "SNMPv2c"|
|max_repetitions|integer|Valor máximo de repetição para [requisições SNMP bulk nativas](#native-snmp-bulk-requests) (GetBulkRequest-PDUs).<br>Usado apenas para itens `discovery[]` e `walk[]` em SNMPv2 e v3.<br><br>Padrão: 10.|
|securityname|string|Nome de segurança SNMPv3.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3"|
|securitylevel|integer|Nível de segurança SNMPv3.<br><br>Valores possíveis:<br>0 - *(padrão)* - noAuthNoPriv;<br>1 - authNoPriv;<br>2 - authPriv.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3"|
|authpassphrase|string|Senha de autenticação SNMPv3.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3" e `securitylevel` estiver definido como "authNoPriv" ou "authPriv"|
|privpassphrase|string|Senha de privacidade SNMPv3.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3" e `securitylevel` estiver definido como "authPriv"|
|authprotocol|integer|Protocolo de autenticação SNMPv3.<br><br>Valores possíveis:<br>0 - *(padrão)* - MD5;<br>1 - SHA1;<br>2 - SHA224;<br>3 - SHA256;<br>4 - SHA384;<br>5 - SHA512.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3" e `securitylevel` estiver definido como "authNoPriv" ou "authPriv"|
|privprotocol|integer|Protocolo de privacidade SNMPv3. Usado apenas por interfaces SNMPv3.<br><br>Valores possíveis:<br>0 - *(padrão)* - DES;<br>1 - AES128;<br>2 - AES192;<br>3 - AES256;<br>4 - AES192C;<br>5 - AES256C.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3" e `securitylevel` estiver definido como "authPriv"|
|contextname|string|Nome do contexto SNMPv3.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `version` estiver definido como "SNMPv3"|

[comment]: # ({/9759a2a3-6ea1b012})
