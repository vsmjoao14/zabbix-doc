[comment]: # aside: 1

[comment]: # ({94e18e5a-7ed888d2})
# Objeto de interface de host

Os seguintes objetos estão diretamente relacionados à API `hostinterface`.

[comment]: # ({/94e18e5a-7ed888d2})

[comment]: # ({2e033569-ce77a3b0})
### Interface do host

O objeto de interface do host possui as seguintes propriedades.

::: noteimportant
Observe que as propriedades `ip` e `dns` são *obrigatórias* para operações de criação.
Se você não quiser usar DNS, defina-o como uma string vazia.
:::

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|interfaceid|ID|ID da interface.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|available|integer|Disponibilidade da interface do host.<br><br>Valores possíveis:<br>0 - *(padrão)* desconhecido;<br>1 - disponível;<br>2 - indisponível.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|hostid|ID|ID do host ao qual a interface pertence.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*<br>- *obrigatório* para operações de criação|
|type|integer|Tipo de interface.<br><br>Valores possíveis:<br>1 - Agent;<br>2 - SNMP;<br>3 - IPMI;<br>4 - JMX.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|ip|string|Endereço IP usado pela interface.<br><br>Pode ser vazio se a conexão for feita via DNS.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|dns|string|Nome DNS usado pela interface.<br><br>Pode ser vazio se a conexão for feita via IP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|port|string|Número da porta usada pela interface.<br>Pode conter macros de usuário.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|useip|integer|Se a conexão deve ser feita via IP.<br><br>Valores possíveis:<br>0 - conectar usando o nome DNS do host;<br>1 - conectar usando o endereço IP do host.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|main|integer|Se a interface é usada como padrão no host. Apenas uma interface de cada tipo pode ser definida como padrão em um host.<br><br>Valores possíveis:<br>0 - não é padrão;<br>1 - padrão.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|details|object|Objeto [details](#details) adicional para a interface.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` for definido como "SNMP"|
|disable\_until|timestamp|O próximo horário de coleta de uma interface de host indisponível.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|error|string|Texto do erro se a interface do host estiver indisponível.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|errors\_from|timestamp|Horário em que a interface do host ficou indisponível.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/2e033569-ce77a3b0})

[comment]: # ({58c84008-3bb71fcc})
#### Detalhes

O objeto details possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|version|integer|Versão da interface SNMP.<br><br>Valores possíveis:<br>1 - SNMPv1;<br>2 - SNMPv2c;<br>3 - SNMPv3.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|bulk|integer|Se deve usar requisições SNMP bulk.<br><br>Valores possíveis:<br>0 - não usar requisições bulk;<br>1 - (padrão) - usar requisições bulk.|
|community|string|Comunidade SNMP. Usado apenas por interfaces SNMPv1 e SNMPv2.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `version` estiver definido como "SNMPv1" ou "SNMPv2c"|
|max_repetitions|integer|Valor máximo de repetição para [requisições SNMP bulk nativas](#native-snmp-bulk-requests) (GetBulkRequest-PDUs).<br>Usado apenas para items `discovery[]` e `walk[]` em SNMPv2 e v3.<br><br>Padrão: 10.|
|securityname|string|Nome de segurança SNMPv3. Usado apenas por interfaces SNMPv3.|
|securitylevel|integer|Nível de segurança SNMPv3. Usado apenas por interfaces SNMPv3.<br><br>Valores possíveis:<br>0 - (padrão) - noAuthNoPriv;<br>1 - authNoPriv;<br>2 - authPriv.|
|authpassphrase|string|Senha de autenticação SNMPv3. Usado apenas por interfaces SNMPv3.|
|privpassphrase|string|Senha de privacidade SNMPv3. Usado apenas por interfaces SNMPv3.|
|authprotocol|integer|Protocolo de autenticação SNMPv3. Usado apenas por interfaces SNMPv3.<br><br>Valores possíveis:<br>0 - (padrão) - MD5;<br>1 - SHA1;<br>2 - SHA224;<br>3 - SHA256;<br>4 - SHA384;<br>5 - SHA512.|
|privprotocol|integer|Protocolo de privacidade SNMPv3. Usado apenas por interfaces SNMPv3.<br><br>Valores possíveis:<br>0 - (padrão) - DES;<br>1 - AES128;<br>2 - AES192;<br>3 - AES256;<br>4 - AES192C;<br>5 - AES256C.|
|contextname|string|Nome do contexto SNMPv3. Usado apenas por interfaces SNMPv3.|

[comment]: # ({/58c84008-3bb71fcc})
