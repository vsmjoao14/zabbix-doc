[comment]: # aside: 1

[comment]: # ({542c5bc0-de6776f4})
# Objeto de registro automático

Os seguintes objetos estão diretamente relacionados à API de `autoregistration`.

[comment]: # ({/542c5bc0-de6776f4})

[comment]: # ({651a8425-1e4b66e4})
### Autoregistration

O objeto de autoregistro possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tls\_accept|integer|Tipo de conexões de entrada permitidas para autoregistro.<br><br>Valores possíveis:<br>1 - permitir conexões não criptografadas;<br>2 - permitir TLS com PSK;<br>3 - permitir conexões não criptografadas e TLS com PSK.|
|tls\_psk\_identity|string|Identidade PSK; deve ser pareada com apenas um PSK (entre [autoregistration](/manual/api/reference/autoregistration/object), [hosts](/manual/api/reference/host/object) e [proxies](/manual/api/reference/proxy/object)).<br><br>Não inclua informações sensíveis na identidade PSK, pois ela é enviada sem criptografia pela rede para informar ao receptor qual PSK usar.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *apenas gravação*|
|tls\_psk|string|Chave pré-compartilhada (PSK); deve ter pelo menos 32 dígitos hexadecimais.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *apenas gravação*|

[comment]: # ({/651a8425-1e4b66e4})
