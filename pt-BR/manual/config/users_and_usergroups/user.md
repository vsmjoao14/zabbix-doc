[comment]: # ({6f10822d-6f10822d})
# 1 Configurando um usuário

[comment]: # ({/6f10822d-6f10822d})

[comment]: # ({1b3b13d9-5f8fb5e5})
#### Visão geral

A instalação inicial do Zabbix possui dois usuários predefinidos:

-   *Admin* - um [superusuário](/manual/config/users_and_usergroups/permissions#user_types) do Zabbix com permissões totais.
-   *guest* - um [usuário](/manual/config/users_and_usergroups/permissions#user_types) especial do Zabbix. O usuário 'guest' está desabilitado por padrão. Se você adicioná-lo ao grupo de usuários Guests, poderá fazer login com esse usuário e acessar as páginas de monitoramento no Zabbix. Observe que, por padrão, o 'guest' não possui permissões sobre objetos do Zabbix.

Para configurar um usuário:

-   Vá para *Usuários → Usuários*.
-   Clique em *Criar usuário* (ou em um nome de usuário para editar um usuário existente).
-   Edite os atributos do usuário no formulário.

[comment]: # ({/1b3b13d9-5f8fb5e5})

[comment]: # ({12b16e04-2b69e181})
#### Atributos gerais

A aba *Usuário* contém os atributos gerais do usuário:

![](../../../../assets/en/manual/config/user.png){width="600"}

Todos os campos obrigatórios são marcados com um asterisco vermelho.

|Parâmetro|Descrição|
|--|--------|
|*Nome de usuário*|Nome de usuário único, usado como nome de login.|
|*Nome*|Primeiro nome do usuário (opcional).<br>Se não estiver vazio, será visível nas informações de reconhecimento e nas informações do destinatário da notificação.|
|*Sobrenome*|Sobrenome do usuário (opcional).<br>Se não estiver vazio, será visível nas informações de reconhecimento e nas informações do destinatário da notificação.|
|*Grupos*|Selecione os [grupos de usuários](usergroup) aos quais o usuário pertence. Este campo é auto-completável, então ao começar a digitar o nome de um grupo de usuários será exibida uma lista suspensa com os grupos correspondentes. Role para baixo para selecionar. Alternativamente, clique em *Selecionar* para adicionar grupos. Clique em 'x' para remover o selecionado.<br>A adesão a grupos de usuários determina a quais grupos de hosts e hosts o usuário terá [acesso](permissions).|
|*Senha*|Dois campos para digitar a senha do usuário, ou um botão *Alterar senha* se o usuário já existir.<br>Ao clicar no botão *Alterar senha*, são exibidos dois campos para digitar uma nova senha.<br>Para o usuário com a *Função de superadministrador* alterando sua própria senha, ao clicar no botão *Alterar senha* é exibido um campo adicional para digitar a senha atual (antiga).<br>Em uma alteração de senha bem-sucedida, o usuário para o qual a senha foi alterada será desconectado de todas as sessões ativas.<br>Observe que a senha só pode ser alterada para usuários que utilizam a [autenticação interna](/manual/web_interface/frontend_sections/users/authentication#default-authentication) do Zabbix.|
|*Idioma*|Idioma do frontend do Zabbix.<br>A extensão php gettext é necessária para que as traduções funcionem.|
|*Fuso horário*|Selecione o fuso horário para substituir o [fuso horário](/manual/web_interface/time_zone#overview) global no nível do usuário ou selecione **Padrão do sistema** para usar as configurações globais de fuso horário.|
|*Tema*|Define como o frontend será exibido:<br>**Padrão do sistema** - usa as configurações padrão do sistema<br>**Azul** - tema azul padrão<br>**Escuro** - tema escuro alternativo<br>**Alto contraste claro** - tema claro com alto contraste<br>**Alto contraste escuro** - tema escuro com alto contraste|
|*Login automático*|Marque esta caixa para que o Zabbix lembre do usuário e faça o login automaticamente por 30 dias.<br>Ao fazer login com [*Lembrar por 30 dias*](/manual/quickstart/login#persistent-login):<br>- O logout automático é redefinido (a sessão persiste por 30 dias).<br>- O login automático é ativado para reautenticação contínua.<br>Ao fazer login sem *Lembrar por 30 dias*:<br>- O login automático é ativado para reautenticação contínua.<br>- O logout automático permanece regido pela configuração padrão de tempo limite.<br>Cookies do navegador são usados para isso.|
|*Logout automático*|Com esta caixa marcada, o usuário será desconectado automaticamente após a quantidade definida de segundos (mínimo de 90 segundos, máximo de 1 dia).<br>Observe que esta configuração é substituída se [*Lembrar por 30 dias*](/manual/quickstart/login#persistent-login) estiver ativado, pois a sessão é estendida por todo o período.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 90s, 5m, 2h, 1d.<br>Observe que esta opção não funcionará:<br>\* Se a opção de configuração global "Mostrar aviso se o servidor Zabbix estiver inativo" estiver ativada e o frontend do Zabbix for mantido aberto.<br>\* Quando as páginas do menu Monitoramento realizam atualizações de informações em segundo plano.<br>\* Se fizer login com a opção *Lembrar por 30 dias* marcada.|
|*Atualização*|Defina a taxa de atualização usada para gráficos, dados em texto simples, etc. Pode ser definido como 0 para desativar.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo, 90s, 5m, 1h.|
|*Linhas por página*|Você pode determinar quantas linhas por página serão exibidas nas listas.|
|*URL (após login)*|Você pode fazer com que o Zabbix transfira o usuário para uma URL específica após o login bem-sucedido, por exemplo, para a página *Problemas*.|

[comment]: # ({/12b16e04-2b69e181})

[comment]: # ({6e290608-f35e11e2})
#### Mídia do usuário

A aba *Mídia* contém uma lista de todas as mídias definidas para o usuário.
As mídias são usadas para o envio de notificações.

![](../../../../assets/en/manual/config/user_media.png){width="600"}

Clique em *Adicionar* para atribuir uma mídia ao usuário.

Se o tipo de mídia foi desabilitado:

-   Um ícone de informação amarelo é exibido após o nome.
-   *Desabilitado* é exibido na coluna Status.

Veja a seção [Tipos de mídia](/manual/config/notifications/media#user_media)
para detalhes sobre como configurar a mídia do usuário.

[comment]: # ({/6e290608-f35e11e2})

[comment]: # ({07399e01-bc3b9c76})
#### Permissões

A aba *Permissões* contém informações sobre os seguintes elementos:

-   Função do usuário (obrigatória para qualquer usuário recém-criado) que só pode ser alterada por um usuário do tipo *Super admin*.

::: noteimportant
Usuários não podem ser criados sem uma [função de usuário](/manual/config/users_and_usergroups/permissions#user-roles) (exceto com a [User API](/manual/api/reference/user/object) do Zabbix).
Usuários criados anteriormente que não possuem uma função ainda podem ser editados sem atribuir uma função a eles.
No entanto, uma vez que uma função é atribuída, ela só pode ser alterada, não removida.
<br><br>
Observe que usuários sem função podem fazer login no Zabbix apenas usando autenticação [LDAP](/manual/web_interface/frontend_sections/users/authentication/ldap) ou [SAML](/manual/web_interface/frontend_sections/users/authentication/saml), desde que suas informações LDAP/SAML correspondam aos mapeamentos de grupos de usuários configurados no Zabbix.
:::

-   Tipo de usuário (*User*, *Admin*, *Super admin*) que é definido na configuração da função do usuário.
-   Grupos de hosts e templates aos quais o usuário tem acesso.
    -   Usuários do tipo *User* e *Admin*, por padrão, não têm acesso a nenhum grupo, template ou host.
        Para conceder esse acesso, os usuários devem ser incluídos em grupos de usuários configurados com permissões para as entidades relevantes.
-   Direitos de acesso a seções e elementos do frontend do Zabbix, módulos e métodos da API.
    -   Elementos com acesso permitido são exibidos em verde, enquanto aqueles com acesso negado - em cinza claro.
-   Direitos para executar ações específicas.
    -   Ações que o usuário tem permissão para executar são exibidas em verde, enquanto aquelas que são negadas - em cinza claro.

Consulte a página [Permissões](permissions) para mais detalhes.

[comment]: # ({/07399e01-bc3b9c76})
