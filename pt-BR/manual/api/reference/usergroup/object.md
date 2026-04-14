[comment]: # aside: 1

[comment]: # ({4ed090ac-119c5103})
# Objeto de grupo de usuários

Os seguintes objetos estão diretamente relacionados à API `usergroup`.

[comment]: # ({/4ed090ac-119c5103})

[comment]: # ({0fec7aa1-3c2622e5})
### Grupo de usuários

O objeto grupo de usuários possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|usrgrpid|ID|ID do grupo de usuários.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *somente leitura*<br>- *obrigatório* para operações de atualização|
|name|string|Nome do grupo de usuários.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|
|debug\_mode|integer|Se o modo de depuração está habilitado ou desabilitado.<br><br>Valores possíveis:<br>0 - *(padrão)* desabilitado;<br>1 - habilitado.|
|gui\_access|integer|Método de autenticação no frontend dos usuários do grupo.<br><br>Valores possíveis:<br>0 - *(padrão)* usar o método de autenticação padrão do sistema;<br>1 - usar autenticação interna;<br>2 - usar autenticação LDAP;<br>3 - desabilitar o acesso ao frontend.|
|mfa\_status|integer|Se a MFA está habilitada ou desabilitada para os usuários do grupo.<br><br>Valores possíveis:<br>0 - desabilitada (para todos os métodos de MFA configurados);<br>1 - habilitada (para todos os métodos de MFA configurados).|
|mfaid|ID|[Método de MFA](/manual/api/reference/mfa/object) usado para os usuários do grupo.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* para usuários do tipo *Super admin* (desde o Zabbix 7.0.9)<br>- *suportado* se `mfa_status` do [objeto Authentication](/manual/api/reference/authentication/object#authentication) estiver definido como "Habilitado"|
|users\_status|integer|Se o grupo de usuários está habilitado ou desabilitado.<br>Para usuários [desprovisionados](/manual/web_interface/frontend_sections/users/authentication#configuration), o grupo de usuários não pode ser habilitado.<br><br>Valores possíveis:<br>0 - *(padrão)* habilitado;<br>1 - desabilitado.|
|userdirectoryid|ID|ID do diretório de usuários usado para autenticação.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* para usuários do tipo *Super admin* (desde o Zabbix 7.0.9)<br>- *suportado* se `gui_access` estiver definido como "usar o método de autenticação padrão do sistema" ou "usar autenticação LDAP"|

[comment]: # ({/0fec7aa1-3c2622e5})

[comment]: # ({28634bb8-ba46c802})
### Permissão

O objeto de permissão possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|id|ID|ID do grupo de hosts ou grupo de templates para adicionar permissão.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|permission|integer|Nível de acesso ao grupo de hosts ou grupo de templates.<br><br>Valores possíveis:<br>0 - acesso negado;<br>2 - acesso somente leitura;<br>3 - acesso leitura e escrita.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* para operações de criação|

[comment]: # ({/28634bb8-ba46c802})

[comment]: # ({fe7438fa-33ad932c})
### Permissão baseada em tag

O objeto de permissão baseada em tag possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|groupid|ID|ID do grupo de hosts ao qual adicionar permissão.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório*|
|tag|string|Nome da tag.|
|value|string|Valor da tag.|

[comment]: # ({/fe7438fa-33ad932c})
