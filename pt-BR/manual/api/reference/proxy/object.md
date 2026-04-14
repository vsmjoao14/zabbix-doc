[comment]: # aside: 1

[comment]: # ({7bc64dbb-7b0425dd})
# Objeto proxy

Os seguintes objetos estão diretamente relacionados à API de `proxy`.

[comment]: # ({/7bc64dbb-7b0425dd})

[comment]: # ({f5bfc5ed-52ccb0be})
### Proxy

O objeto proxy possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|proxyid|ID|ID do proxy.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do proxy.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|proxy_groupid|ID|ID do grupo de proxy.<br><br>0 - o proxy não está atribuído a nenhum grupo de proxy.|
|local_address|string|Endereço para agents ativos. Endereço IP ou nome DNS para conectar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `proxy_groupid` não for `0`|
|local_port|string|Número da porta local do proxy para conectar.<br><br>Macros de usuário são suportadas.<br><br>Padrão: 10051.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `proxy_groupid` não for `0`|
|operating_mode|integer|Tipo de proxy.<br><br>Valores possíveis:<br>0 - proxy ativo;<br>1 - proxy passivo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|description|text|Descrição do proxy.|
|lastaccess|timestamp|Hora em que o proxy se conectou pela última vez ao server.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|address|string|Endereço IP ou nome DNS para conectar.<br><br>Macros de usuário são suportadas.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se o modo de operação do Zabbix proxy for passivo|
|port|string|Número da porta para conectar.<br><br>Macros de usuário são suportadas.<br><br>Padrão: 10051.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se o modo de operação do Zabbix proxy for passivo|
|allowed_addresses|string|Endereços IP ou nomes DNS separados por vírgula do Zabbix proxy ativo.|
|tls\_connect|integer|Conexões para o host.<br><br>Valores possíveis:<br>1 - *(padrão)* Sem criptografia;<br>2 - PSK;<br>4 - certificado.|
|tls\_accept|integer|Conexões do host.<br><br>Valores possíveis de bitmap:<br>1 - *(padrão)* Sem criptografia;<br>2 - PSK;<br>4 - certificado.<br><br>Este é um campo de máscara de bits; qualquer soma dos valores possíveis de bitmap é aceitável (por exemplo, 6 para PSK e certificado).|
|tls\_issuer|string|Emissor do certificado.|
|tls\_subject|string|Assunto do certificado.|
|tls\_psk\_identity|string|Identidade PSK; deve ser pareada com apenas um PSK (entre [autoregistration](/manual/api/reference/autoregistration/object), [hosts](/manual/api/reference/host/object) e [proxies](/manual/api/reference/proxy/object)).<br><br>Não inclua informações sensíveis na identidade PSK, pois ela é enviada sem criptografia pela rede para informar ao receptor qual PSK usar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente gravação*<br>- *obrigatório* se `tls_connect` estiver definido como "PSK" ou `tls_accept` contiver o bit "PSK"|
|tls\_psk|string|Chave pré-compartilhada (PSK); deve ter pelo menos 32 dígitos hexadecimais.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente gravação*<br>- *obrigatório* se `tls_connect` estiver definido como "PSK" ou `tls_accept` contiver o bit "PSK"|
|custom\_timeouts|integer|Se deve substituir os timeouts globais de item no nível do proxy.<br><br>Valores possíveis:<br>0 - *(padrão)* usar configurações globais;<br>1 - substituir timeouts.|
|timeout\_zabbix\_agent|string|Não gastar mais do que `timeout_*` segundos no processamento.<br>Aceita segundos ou unidade de tempo com sufixo (por exemplo, 30s, 1m). Também aceita macros de usuário.<br><br>Faixa de valores possíveis: 1-600s.<br><br>Padrão: "".<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `custom_timeouts` estiver definido como `1`.|
|timeout\_simple\_check|^|^|
|timeout\_snmp\_agent|^|^|
|timeout\_external\_check|^|^|
|timeout\_db\_monitor|^|^|
|timeout\_http\_agent|^|^|
|timeout\_ssh\_agent|^|^|
|timeout\_telnet\_agent|^|^|
|timeout\_script|^|^|
|timeout\_browser|^|^|
|version|integer|Versão do proxy.<br><br>Número de versão do Zabbix em três partes, onde dois dígitos decimais são usados para cada parte, por exemplo, 60401 para a versão 6.4.1, 70002 para a versão 7.0.2, etc.<br>0 - Versão do proxy desconhecida.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|compatibility|integer|Versão do proxy em comparação com a versão do Zabbix server.<br><br>Valores possíveis:<br>0 - Indefinido;<br>1 - Versão atual (proxy e server têm a mesma versão principal);<br>2 - Versão desatualizada (a versão do proxy é mais antiga que a versão do server, mas é parcialmente suportada);<br>3 - Versão não suportada (a versão do proxy é mais antiga que a versão anterior LTS do server ou a versão principal do server é mais antiga que a versão principal do proxy).<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|state|integer|Estado do proxy.<br><br>Valores possíveis:<br>0 - Desconhecido;<br>1 - Offline;<br>2 - Online.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/f5bfc5ed-52ccb0be})

