[comment]: # ({8d34cfb0-851ae152})
# 4 Tokens API

[comment]: # ({/8d34cfb0-851ae152})

[comment]: # ({463434e8-7d7a0a5c})
#### Visão geral

Esta seção permite criar e gerenciar tokens de API.

![](../../../../../assets/en/manual/web_interface/api_tokens.png){width="600"}

Você pode filtrar tokens de API por nome, usuários aos quais os tokens estão atribuídos, data de expiração, usuários que criaram tokens ou status (habilitado/desabilitado). Clique no status do token na lista para habilitar/desabilitar rapidamente um token. Você também pode habilitar/desabilitar vários tokens selecionando-os na lista e, em seguida, clicando nos botões *Habilitar/Desabilitar* abaixo da lista.

Para criar um novo token, pressione o botão *Criar token de API* no canto superior direito e preencha os campos obrigatórios na tela de configuração do token:

![](../../../../../assets/en/manual/web_interface/frontend_sections/administration/general_token_conf.png)

|Parâmetro|Descrição|
|--|--------|
|Nome|Nome visível do token.|
|Usuário|Usuário ao qual o token deve ser atribuído. Para selecionar rapidamente um usuário, comece a digitar o nome de usuário, nome ou sobrenome e, em seguida, selecione o usuário desejado na lista de preenchimento automático. Alternativamente, você pode pressionar o botão *Selecionar* e selecionar um usuário da lista completa de usuários. Um token pode ser atribuído apenas a um usuário.|
|Descrição|Descrição opcional do token.|
|Definir data e hora de expiração|Desmarque esta caixa se um token não deve ter uma data de expiração.|
|Data de expiração|Clique no ícone do calendário para selecionar a data de expiração do token ou insira a data manualmente no formato AAAA-MM-DD hh:mm:ss|
|Habilitado|Desmarque esta caixa se você precisar criar um token em estado desabilitado.|

Pressione Adicionar para criar um token. Na próxima tela, copie e salve em um local seguro o valor do *Token de autenticação* **antes de fechar a página** e, em seguida, pressione Fechar. O token aparecerá na lista.

::: notewarning
O valor do *Token de autenticação* não pode ser visualizado novamente posteriormente. Ele só está disponível imediatamente após a criação de um token. Se você perder um token salvo, terá que regenerá-lo e, ao fazer isso, será criada uma nova string de autorização.
:::

Clique no nome do token para editar o nome, descrição, configurações de data de expiração ou status do token. Observe que não é possível alterar para qual usuário o token está atribuído. Pressione o botão *Atualizar* para salvar as alterações. Se um token foi perdido ou exposto, você pode pressionar o botão *Regenerar* para gerar um novo valor de token. Uma caixa de diálogo de confirmação aparecerá, pedindo para confirmar esta operação, pois, após prosseguir, o token gerado anteriormente se tornará inválido.

Usuários sem acesso à seção de menu *Administração* podem ver e modificar detalhes dos tokens atribuídos a eles em *Perfil do usuário → Tokens de API* [seção](/manual/web_interface/user_profile#api_tokens) somente se *Gerenciar tokens de API* estiver permitido em suas permissões de [função de usuário](/manual/web_interface/frontend_sections/users/user_roles).

[comment]: # ({/463434e8-7d7a0a5c})
