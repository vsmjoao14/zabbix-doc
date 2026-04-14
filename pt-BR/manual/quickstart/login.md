[comment]: # ({3f54a0e9-3f54a0e9})
# 1 Autenticando e configurando usuário

[comment]: # ({/3f54a0e9-3f54a0e9})

[comment]: # ({f6cb6160-f6cb6160})
#### Visão geral

Nesta seção você aprenderá como autenticar e configurar um usuário
de sistema no Zabbix.

[comment]: # ({/f6cb6160-f6cb6160})

[comment]: # ({bb8c87fc-6cb1478f})
#### Login

![](../../../assets/en/manual/quickstart/login.png){width="350"}

Esta é a tela de boas-vindas do Zabbix. Digite o nome de usuário **Admin** com a senha **zabbix** para fazer login como [superusuário do Zabbix](/manual/config/users_and_usergroups/permissions). O acesso a todas as seções do menu será concedido.

Por motivos de segurança, é altamente recomendável alterar a [senha](/manual/web_interface/user_profile#user-profile) padrão da conta Admin imediatamente após o primeiro login.

[comment]: # ({/bb8c87fc-6cb1478f})

[comment]: # ({6a0b871c-92493f62})
##### Login persistente
Para permanecer logado por até 30 dias, selecione *Lembrar por 30 dias* antes de clicar em *Entrar*.

Lembrar por 30 dias ativado:

  - Sua sessão permanece ativa por 30 dias.
  - O [*Logout automático*](/manual/web_interface/user_profile#user-profile) é substituído, mantendo você logado até o final do período.
  - Você será logado automaticamente em visitas futuras dentro de 30 dias sem precisar digitar as credenciais novamente.

Lembrar por 30 dias desativado:

  - Qualquer login automático previamente ativado é removido.
  - A sessão expirará de acordo com o intervalo de *Logout automático* configurado.

[comment]: # ({/6a0b871c-92493f62})

[comment]: # ({ecf369b8-ecf369b8})
##### Proteção contra ataques de força bruta

No caso de cinco tentativas falhas de autenticação consecutivas, o Zabbix
pausará por 30 segundos para prevenir ataques de força bruta e de dicionário.

O endereço IP de uma tentativa de autenticação falha será exibido após uma
autenticação bem-sucedida.

[comment]: # ({/ecf369b8-ecf369b8})

[comment]: # ({b386a109-6be209b3})
#### Adicionando usuário

Para visualizar informações sobre usuários, vá para *Usuários → Usuários*.

![](../../../assets/en/manual/quickstart/userlist.png){width="600"}

Para adicionar um novo usuário, clique em *Criar usuário*.

No formulário de novo usuário, certifique-se de adicionar seu usuário a um dos
[grupos de usuários](/manual/config/users_and_usergroups/usergroup) existentes,
por exemplo, 'Zabbix administrators'.

![](../../../assets/en/manual/quickstart/new_user.png)

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

Por padrão, novos usuários não têm mídias (métodos de entrega de notificação)
definidas para eles. Para criar uma, vá até a aba 'Mídia' e clique em
*Adicionar*.

![](../../../assets/en/manual/quickstart/new_media.png)

Neste pop-up, insira um endereço de e-mail para o usuário.

Você pode especificar um período de tempo em que a mídia estará ativa (veja a página [Especificação de período de tempo](/manual/appendix/time_period) para uma
descrição do formato), por padrão uma mídia está sempre ativa. Você
também pode personalizar os níveis de [severidade do trigger](/manual/config/triggers/severity)
para os quais a mídia estará ativa, mas deixe todos eles
habilitados por enquanto.

Clique em *Adicionar* para salvar a mídia e, em seguida, vá para a aba Permissões.

A aba Permissões possui um campo obrigatório *Função*. A função determina quais
elementos do frontend o usuário pode visualizar e quais ações ele tem permissão para
executar. Pressione Selecionar e selecione uma das funções da lista. Por
exemplo, selecione *Função de administrador* para permitir o acesso a todas as seções do frontend do Zabbix, exceto Administração. Posteriormente, você pode modificar as permissões ou criar mais funções de usuário. Ao selecionar uma função, as permissões aparecerão na mesma aba:

![user\_permissions.png](../../../assets/en/manual/config/user_permissions.png){width="600"}


Clique em *Adicionar* no formulário de propriedades do usuário para salvar o usuário. O novo usuário
aparece na lista de usuários.

![](../../../assets/en/manual/quickstart/userlist2.png){width="600"}

[comment]: # ({/b386a109-6be209b3})

[comment]: # ({171fd3bb-6e8f46b1})
##### Adicionando permissões

Por padrão, um novo usuário não tem permissões para acessar hosts e templates. Para conceder direitos ao usuário, clique no grupo do usuário na coluna *Grupos* (neste caso - 'Zabbix administrators'). No formulário de propriedades do grupo, vá para a aba *Permissões de host* para atribuir permissões aos grupos de hosts. Clique em ![](../../../assets/en/manual/config/add_link.png){class="nozoom"} para que o campo de seleção de grupo de hosts seja exibido:

![](../../../assets/en/manual/quickstart/group_permissions.png){width="600"}

Em seguida, clique em *Selecionar* ao lado do campo para ver a lista de grupos de hosts.
Este usuário terá acesso somente leitura ao grupo *Linux servers*,
então marque a caixa de seleção apropriada na lista e clique em *Selecionar* para confirmar sua escolha.

![](../../../assets/en/manual/quickstart/add_permissions.png){width="600"}

Clique no botão *Leitura* para definir o nível de permissão e depois em *Atualizar* para salvar as alterações feitas na configuração do grupo de usuários.

Para conceder permissões a templates, você precisará alternar para a aba *Permissões de template* e especificar os grupos de templates.

::: noteimportant
No Zabbix, os direitos de acesso a hosts e templates são atribuídos a
[grupos de usuários](/manual/config/users_and_usergroups/usergroup), não a
usuários individuais.
:::

Pronto! Você pode tentar fazer login usando as credenciais do novo usuário.

[comment]: # ({/171fd3bb-6e8f46b1})
