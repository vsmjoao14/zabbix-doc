[comment]: # ({1762e554-4d2e7993})
# 3 Usuários

[comment]: # ({/1762e554-4d2e7993})

[comment]: # ({aa8925de-a4ab546e})
#### Visão geral

Na seção *Usuários → Usuários* são mantidos os usuários do sistema.

[comment]: # ({/aa8925de-a4ab546e})

[comment]: # ({b3d8be9d-78d54ef9})
#### Usuários

Uma lista de usuários existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/users.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome de usuário*|Nome de usuário para login no Zabbix. Clicar no nome de usuário abre o [formulário de configuração](/manual/config/users_and_usergroups/user) do usuário.|
|*Nome*|Primeiro nome do usuário.|
|*Sobrenome*|Segundo nome do usuário.|
|*Função do usuário*|A [função do usuário](/manual/web_interface/frontend_sections/users/user_roles) é exibida.|
|*Grupos*|Os grupos dos quais o usuário é membro são listados. Clicar no nome do grupo de usuários abre o formulário de configuração do grupo. Grupos desabilitados são exibidos em vermelho.|
|*Está online?*|O status online do usuário é exibido - *Sim* ou *Não*. O horário da última atividade do usuário é exibido entre parênteses.|
|*Login*|O status de login do usuário é exibido - *Ok* ou *Bloqueado*. Um usuário pode ser temporariamente bloqueado ao exceder o número de tentativas de login malsucedidas definido na seção *[Administração → Geral → Outros](/manual/web_interface/frontend_sections/administration/general#other_parameters)* (cinco por padrão). Clicando em *Bloqueado* você pode desbloquear o usuário.|
|*Acesso ao frontend*|O nível de acesso ao frontend é exibido - *Padrão do sistema*, *Interno*, *LDAP* ou *Desabilitado*, dependendo do que está definido para todo o grupo de usuários.|
|*Acesso à API*|O status de acesso à API é exibido - *Habilitado* ou *Desabilitado*, dependendo do que está definido para a função do usuário.|
|*Modo de depuração*|O status do modo de depuração é exibido - *Habilitado* ou *Desabilitado*, dependendo do que está definido para todo o grupo de usuários.|
|*Status*|O status do usuário é exibido - *Habilitado* ou *Desabilitado*, dependendo do que está definido para todo o grupo de usuários.|
|*Provisionado*|A data em que o usuário foi provisionado pela última vez é exibida.<br>Usado para usuários criados por provisionamento JIT de LDAP/SAML.|
|*Info*|Informações sobre erros são exibidas.<br>Um aviso amarelo é exibido para usuários sem grupos de usuários.<br>Um aviso vermelho é exibido para usuários sem funções e para usuários sem funções e grupos de usuários.|

Para configurar um novo usuário, clique no botão *Criar usuário* no canto superior direito.

[comment]: # ({/b3d8be9d-78d54ef9})

[comment]: # ({0c6d6faf-4439c153})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

-   *Provisionar agora* - atualiza as informações do usuário a partir do LDAP (esta opção só é habilitada se um usuário [LDAP](/manual/web_interface/frontend_sections/users/authentication/ldap) for selecionado)
-   *Redefinir segredo TOTP* - redefine os segredos TOTP do usuário para todos os métodos TOTP e exclui a sessão do usuário (esta opção só é habilitada se o [MFA](/manual/web_interface/frontend_sections/users/authentication/mfa) estiver habilitado; para usuários sem segredos TOTP, sua sessão não será excluída)
-   *Desbloquear* - reabilita o acesso ao sistema para usuários bloqueados
-   *Excluir* - exclui os usuários

Para usar essas opções, marque as caixas de seleção antes dos respectivos usuários e clique no botão desejado.

[comment]: # ({/0c6d6faf-4439c153})

[comment]: # ({e38d4c53-84060895})
##### Usando o filtro

Você pode usar o filtro para exibir apenas os usuários que lhe interessam.
Para melhor desempenho na pesquisa, os dados são pesquisados com macros não resolvidas.

O link *Filtro* está disponível acima da lista de usuários. Se você clicar nele,
um filtro ficará disponível onde você pode filtrar usuários por nome de usuário,
nome, sobrenome, função do usuário e grupo de usuários.

![](../../../../../assets/pt/manual/web_interface/user_filter.png){width="600"}

[comment]: # ({/e38d4c53-84060895})
