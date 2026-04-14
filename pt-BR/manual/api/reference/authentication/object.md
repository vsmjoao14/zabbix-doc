[comment]: # aside: 1

[comment]: # ({1ee49cda-e73a60a4})
# Objeto de autenticação

Os objetos a seguir estão diretamente relacionados à API de autenticação.

[comment]: # ({/1ee49cda-e73a60a4})

[comment]: # ({21f35a52-2df9176c})
### Autenticação

O objeto de autenticação possui as seguintes propriedades.

|Propriedade|[Tipo](/manual/api/reference_commentary#data-types)|Descrição|
|--|--|------|
|authentication\_type|integer|Autenticação padrão.<br><br>Valores possíveis:<br>0 - *(padrão)* Interna;<br>1 - LDAP.|
|http\_auth\_enabled|integer|Autenticação HTTP.<br><br>Valores possíveis:<br>0 - *(padrão)* Desabilitada;<br>1 - Habilitada.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `$ALLOW_HTTP_AUTH` estiver habilitado no [arquivo de configuração do frontend](/manual/installation/frontend#install) (*zabbix.conf.php*).|
|http\_login\_form|integer|Formulário de login padrão.<br><br>Valores possíveis:<br>0 - *(padrão)* Formulário de login do Zabbix;<br>1 - Formulário de login HTTP.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `$ALLOW_HTTP_AUTH` estiver habilitado no [arquivo de configuração do frontend](/manual/installation/frontend#install) (*zabbix.conf.php*).|
|http\_strip\_domains|string|Nome do domínio a ser removido.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `$ALLOW_HTTP_AUTH` estiver habilitado no [arquivo de configuração do frontend](/manual/installation/frontend#install) (*zabbix.conf.php*).|
|http\_case\_sensitive|integer|Login HTTP com diferenciação de maiúsculas e minúsculas.<br><br>Valores possíveis:<br>0 - Desligado;<br>1 - *(padrão)* Ligado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *suportado* se `$ALLOW_HTTP_AUTH` estiver habilitado no [arquivo de configuração do frontend](/manual/installation/frontend#install) (*zabbix.conf.php*).|
|ldap\_auth\_enabled|integer|Autenticação LDAP.<br><br>Valores possíveis:<br>0 - *(padrão)* Desabilitada;<br>1 - Habilitada.|
|ldap\_case\_sensitive|integer|Login LDAP com diferenciação de maiúsculas e minúsculas.<br><br>Valores possíveis:<br>0 - Desligado;<br>1 - *(padrão)* Ligado.|
|ldap\_userdirectoryid|ID|ID do diretório de usuário padrão para autenticação LDAP.<br>Usado para grupos de usuários com `gui_access` definido como LDAP ou Padrão do sistema.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `ldap_auth_enabled` estiver definido como "Habilitada"|
|saml\_auth\_enabled|integer|Autenticação SAML.<br><br>Valores possíveis:<br>0 - *(padrão)* Desabilitada;<br>1 - Habilitada.|
|saml\_case\_sensitive|integer|Login SAML com diferenciação de maiúsculas e minúsculas.<br><br>Valores possíveis:<br>0 - Desligado;<br>1 - *(padrão)* Ligado.|
|passwd\_min\_length|integer|Requisito de comprimento mínimo da senha.<br><br>Os valores possíveis variam de 1 a 70.<br><br>Padrão: 8.|
|passwd\_check\_rules|integer|Regras de verificação de senha.<br><br>Valores possíveis de bitmap:<br>0 - Verificar comprimento da senha;<br>1 - Verificar se a senha usa letras latinas maiúsculas e minúsculas;<br>2 - Verificar se a senha usa dígitos;<br>4 - Verificar se a senha usa caracteres especiais;<br>8 - *(padrão)* Verificar se a senha não está na lista de senhas comumente usadas e não contém derivações da palavra "Zabbix" ou nome, sobrenome ou nome de usuário do usuário.<br><br>Este é um campo de máscara de bits; qualquer soma dos valores possíveis de bitmap é aceitável (por exemplo, 15 para verificar todas as regras).|
|ldap\_jit\_status|integer|Status do provisionamento LDAP.<br><br>Valores possíveis:<br>0 - Desabilitado para IdPs LDAP configurados;<br>1 - Habilitado para IdPs LDAP configurados.|
|saml\_jit\_status|integer|Status do provisionamento SAML.<br><br>Valores possíveis:<br>0 - Desabilitado para IdPs SAML configurados;<br>1 - Habilitado para IdPs SAML configurados.|
|jit\_provision\_interval|string|Intervalo de tempo entre as solicitações de provisionamento JIT para o usuário logado.<br>Aceita segundos e unidade de tempo com sufixo com suporte a mês e ano (3600s,60m,1h,1d,1M,1y). Valor mínimo: 1h.<br><br>Padrão: 1h.<br><br>Disponível apenas para provisionamento LDAP.|
|disabled\_usrgrpid|ID|ID do grupo de usuários ao qual atribuir o usuário desprovisionado.<br>O grupo de usuários deve estar desabilitado e não pode ser habilitado ou excluído quando configurado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `ldap_jit_status` estiver definido como "Habilitado para IdPs LDAP configurados" ou `saml_jit_status` estiver definido como "Habilitado para IdPs SAML configurados"|
|mfa\_status|integer|[Autenticação multifator](/manual/web_interface/frontend_sections/users/authentication/mfa).<br><br>Valores possíveis:<br>0 - Desabilitada (para todos os métodos MFA configurados);<br>1 - Habilitada (para todos os métodos MFA configurados).|
|mfaid|ID|[Método MFA](/manual/api/reference/mfa/object) padrão para [grupos de usuários](/manual/api/reference/usergroup/object#user-group) com MFA habilitado.<br><br>[Comportamento da propriedade](/manual/api/reference_commentary#property-behavior):<br>- *obrigatório* se `mfa_status` estiver definido como "Habilitada"|

[comment]: # ({/21f35a52-2df9176c})
