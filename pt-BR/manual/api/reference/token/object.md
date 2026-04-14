[comment]: # aside: 1

[comment]: # ({f169fcba-3683e83d})
# Objeto token

Os seguintes objetos estão diretamente relacionados à API `token`.

[comment]: # ({/f169fcba-3683e83d})

[comment]: # ({c11bffb1-e5e50206})
### Token

O objeto token possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|tokenid|ID|ID do token.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do token.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|description|text|Descrição do token.|
|userid|ID|ID do usuário ao qual o token foi atribuído.<br><br>Padrão: *usuário atual*.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *constante*|
|lastaccess|timestamp|Data e hora mais recente em que o token foi autenticado.<br><br>"0" se o token nunca foi autenticado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|status|integer|Status do token.<br><br>Valores possíveis:<br>0 - *(padrão)* token habilitado;<br>1 - token desabilitado.|
|expires\_at|timestamp|Data e hora de expiração do token.<br><br>"0" para tokens que nunca expiram.|
|created\_at|timestamp|Data e hora de criação do token.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|
|creator\_userid|ID|ID do usuário que criou o token.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*|

[comment]: # ({/c11bffb1-e5e50206})
