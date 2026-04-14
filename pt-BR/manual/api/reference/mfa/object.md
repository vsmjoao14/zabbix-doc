[comment]: # aside:1

[comment]: # ({55e035dc-c8ce81a4})
# Objeto MFA

Os seguintes objetos estão diretamente relacionados à API `mfa`.

[comment]: # ({/55e035dc-c8ce81a4})

[comment]: # ({264055a6-fcc631a5})
### MFA

O objeto MFA (Autenticação Multifator) possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|mfaid|ID|ID do método MFA.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|type|integer|Tipo do método MFA.<br><br>Valores possíveis:<br>1 - TOTP (Senhas de uso único baseadas em tempo);<br>2 - Duo Universal Prompt.|
|name|string|Nome exclusivo do método MFA.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|hash\_function|integer|Tipo de função hash para geração de códigos TOTP.<br><br>Valores possíveis:<br>1 - SHA-1;<br>2 - SHA-256;<br>3 - SHA-512.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "TOTP"|
|code\_length|integer|Comprimento do código de verificação.<br><br>Valores possíveis:<br>6 - 6 dígitos;<br>8 - 8 dígitos.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "TOTP"|
|api\_hostname|string|Nome do host da API fornecido pelo serviço de autenticação Duo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "Duo Universal Prompt"|
|clientid|string|ID do cliente fornecido pelo serviço de autenticação Duo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `type` estiver definido como "Duo Universal Prompt"|
|client\_secret|string|Segredo do cliente fornecido pelo serviço de autenticação Duo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente gravação*<br>- *obrigatório* se `type` estiver definido como "Duo Universal Prompt"|

[comment]: # ({/264055a6-fcc631a5})
