[comment]: # ({bba949fc-bba949fc})
# 3 Configurações do usuário

[comment]: # ({/bba949fc-bba949fc})

[comment]: # ({2cdeed04-2f38d1c3})
#### Visão geral

Dependendo das permissões do papel do usuário, a seção *Configurações do usuário* pode conter as seguintes páginas:

-   *Perfil* ou *Perfil do usuário* - para personalizar certos recursos do frontend do Zabbix.
-   *Tokens de API* - para gerenciar tokens de API atribuídos ao usuário atual.

A lista de páginas disponíveis aparece ao clicar no ícone de usuário ![](../../../assets/en/manual/web_interface/user_profile.png) próximo à parte inferior do menu do Zabbix (não disponível para o usuário *guest*).
Também é possível alternar entre as páginas usando o menu suspenso de título no canto superior esquerdo.

|   |   |
|---|---|
|![](../../../assets/en/manual/web_interface/user_settings_menu.png){width="300"}|![](../../../assets/en/manual/web_interface/user_settings_selector.png){width="300"}|
|Menu de terceiro nível.|Menu suspenso de título.|

[comment]: # ({/2cdeed04-2f38d1c3})

[comment]: # ({a1bb3a9a-8fcf9738})
#### Perfil do usuário

A seção *Perfil do usuário* fornece opções para definir um idioma de interface personalizado, tema de cor, número de linhas exibidas nas listas, etc.
As alterações feitas aqui serão aplicadas apenas ao usuário atual.

A aba *Usuário* permite definir várias preferências do usuário.

![profile.png](../../../assets/en/manual/web_interface/profile.png){width="600"}

|Parâmetro|Descrição|
|--|--------|
|*Senha*|Clique no botão *Alterar senha* para abrir três campos: *Senha antiga*, *Nova senha*, *Nova senha (novamente)*.<br>Ao alterar a senha com sucesso, o usuário será desconectado de todas as sessões ativas.<br>Observe que a senha só pode ser alterada para usuários que utilizam a [autenticação interna](/manual/web_interface/frontend_sections/users/authentication#default-authentication) do Zabbix.|
|*Idioma*|Selecione o idioma da interface de sua preferência ou selecione **Padrão do sistema** para usar as configurações padrão do sistema.<br>Selecionar *English (en_US)* também ativará o formato de data/hora dos EUA no frontend.<br>Para mais informações, consulte [Instalação de idiomas adicionais para o frontend](/manual/appendix/install/locales).|
|*Fuso horário*|Selecione o fuso horário para substituir o [fuso horário](/manual/web_interface/time_zone#overview) global no nível do usuário ou selecione **Padrão do sistema** para usar as configurações globais de fuso horário.|
|*Tema*|Selecione um tema de cor especificamente para o seu perfil:<br>**Padrão do sistema** - usar as configurações padrão do sistema;<br>**Azul** - tema azul padrão;<br>**Escuro** - tema escuro alternativo;<br>**Alto contraste claro** - tema claro com alto contraste;<br>**Alto contraste escuro** - tema escuro com alto contraste.|
|*Login automático*|Marque esta caixa para que o Zabbix se lembre de você e faça o login automaticamente por 30 dias.<br>Ao fazer login com [*Lembrar por 30 dias*](/manual/quickstart/login#persistent-login) ativado:<br>- O temporizador de logout automático é redefinido (a sessão persiste até o final do período de 30 dias).<br>- O login automático é ativado nas visitas subsequentes dentro de 30 dias.<br>Ao fazer login sem *Lembrar por 30 dias*:<br>- O parâmetro de login automático é limpo.<br>- O logout automático segue o tempo limite configurado normalmente.<br>Cookies do navegador são usados para isso.|
|*Logout automático*|Com esta caixa marcada, você será desconectado automaticamente após a quantidade definida de segundos (mínimo de 90 segundos, máximo de 1 dia).<br>Observe que, se fizer login com [*Lembrar por 30 dias*](/manual/quickstart/login#persistent-login) ativado, o temporizador de logout automático é substituído, mantendo sua sessão ativa por todo o período.<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo: 90s, 5m, 2h, 1d.<br>Observe que esta opção não funcionará nos seguintes casos:<br>\* Quando as páginas do menu [*Monitoramento*](/manual/web_interface/frontend_sections/monitoring) realizam atualizações de informações em segundo plano. Caso páginas que estejam atualizando dados em um intervalo de tempo específico (dashboards, gráficos, últimos dados, etc.) sejam deixadas abertas, o tempo de vida da sessão é estendido, desabilitando, respectivamente, o recurso de logout automático.<br>\* Se fizer login com a opção [*Lembrar por 30 dias*](/manual/installation/frontend#log-in) marcada.<br>\* Quando a autenticação é realizada via um Provedor de Identidade SSO (IdP), o logout automático encerra apenas a sessão do Zabbix. A sessão SSO com o IdP permanece ativa, portanto, o usuário pode conseguir fazer login novamente sem digitar uma senha.<br>*Logout automático* também pode aceitar "0", o que significa que o recurso de logout automático será desabilitado após a atualização das configurações do perfil.|
|*Atualizar*|Defina com que frequência as informações nas páginas do menu [*Monitoramento*](/manual/web_interface/frontend_sections/monitoring) serão atualizadas (mínimo de 0 segundos, máximo de 1 hora).<br>[Sufixos de tempo](/manual/appendix/suffixes) são suportados, por exemplo: 30s, 90s, 1m, 1h.|
|*Linhas por página*|Defina quantas linhas serão exibidas por página nas listas. Menos linhas (e menos registros para exibir) resultam em tempos de carregamento mais rápidos.|
|*URL (após login)*|Defina uma URL específica a ser exibida após o login. Em vez do *Dashboard* padrão, pode ser, por exemplo, a URL de *Monitoramento* > *Triggers*.|

A aba *Mídia* permite especificar [detalhes de mídia](/manual/config/notifications/media#user_media) para o usuário, como tipos de mídia e endereços a serem usados e quando usá-los para entregar notificações.

![profile\_b.png](../../../assets/en/manual/web_interface/profile_b.png){width="600"}

Se o tipo de mídia foi desabilitado:

-   um ícone de informação amarelo é exibido após o nome;
-   "Desabilitado" é exibido na coluna *Status*.

::: noteclassic
Apenas usuários do tipo *Admin* e *Super admin* [usuários](/manual/config/users_and_usergroups/permissions#user-types) podem alterar seus próprios detalhes de mídia.
:::

Observe que para usuários provisionados:

-    a mídia do usuário provisionado não pode ser excluída;
-    a mídia do usuário provisionado pode ser desabilitada/habilitada;
-    campos de mídia do usuário provisionado, como *Quando ativo*, *Usar se gravidade* e *Habilitado* podem ser editados manualmente;
-    mídias de usuário adicionais podem ser adicionadas (por exemplo, endereços de e-mail adicionais) para usuários provisionados manualmente;
-    mídias de usuário adicionadas manualmente podem ser excluídas.

A aba *Notificações no frontend* permite definir [notificações globais](/manual/web_interface/user_profile/global_notifications).

[comment]: # ({/a1bb3a9a-8fcf9738})

[comment]: # ({1ecd28f0-960ba61e})
#### Tokens de API

A seção *Tokens de API* permite visualizar os tokens atribuídos ao usuário, editar os detalhes do token e [criar novos tokens](/manual/web_interface/frontend_sections/users/api_tokens).
Esta seção está disponível para um usuário apenas se a ação *Gerenciar tokens de API* estiver permitida nas configurações da [função de usuário](/manual/web_interface/frontend_sections/users/user_roles).

![](../../../assets/pt/manual/web_interface/user_tokens.png){width="600"}

Você pode filtrar os tokens de API por nome, data de expiração ou status (*Habilitado/Desabilitado*).
Clique no status do token na lista para habilitar/desabilitar rapidamente um token.
Você também pode habilitar/desabilitar vários tokens de uma vez, selecionando-os na lista e, em seguida, clicando nos botões *Habilitar/Desabilitar* abaixo da lista.

::: noteimportant
Os usuários não podem visualizar o valor do *Token de autenticação* dos tokens atribuídos a eles no Zabbix.
O valor do *Token de autenticação* é exibido apenas uma vez - imediatamente após a criação de um token.
Se o token for perdido, ele deverá ser gerado novamente.
:::

[comment]: # ({/1ecd28f0-960ba61e})
