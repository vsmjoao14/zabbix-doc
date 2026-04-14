[comment]: # aside: 3

[comment]: # ({a779f906-c17ec0cb})
# Adicionando usuários

[comment]: # ({/a779f906-c17ec0cb})

[comment]: # ({75ecf3d6-9c880c53})
## Introdução

Os exemplos a seguir descrevem como adicionar usuários à sua organização e nós.

:::noteclassic
Copiar, limpar e redefinir a senha do frontend só pode ser realizado pelo proprietário.  
:::

[comment]: # ({/75ecf3d6-9c880c53})

[comment]: # ({13218e8e-a06c0f19})
## Adicionando usuários às organizações

Semelhante aos [usuários](/manual/config/users_and_usergroups) no Zabbix, você pode criar usuários no Zabbix Cloud e atribuir a eles papéis para controlar o que eles podem fazer dentro de uma organização e seus nós.

Para adicionar usuários à sua organização:

1\. Abra a página *Todas as organizações*.

2\. Clique no botão ![](../../assets/en/cloud/quickstart/organization_management_button.png){width="30"} de configurações da organização desejada para acessar o menu de gerenciamento.

![](../../assets/en/cloud/quickstart/private_organization_management.png){width="600"}

3\. Na aba *Usuários* ou *Administradores*, clique em *Adicionar novo usuário*.

4\. Insira o e-mail do usuário e selecione um papel: *Administrador* ou *Usuário*.

Note que selecionar o papel *Usuário* adiciona o usuário à organização, mas não [concede acesso](#adding-users-to-nodes) a nenhum nó.

Cada papel concede um nível diferente de acesso:

- **Usuário** – pode acessar os nós aos quais está atribuído e pode executar tarefas de configuração que **não geram custos**, por exemplo:
  - Gerenciar [filtros de acesso](/cloud/node_configuration#access-filters-tab)
  - Configurar [criptografia](/cloud/node_configuration#encryption-tab)
  - Definir períodos de retenção de [histórico/tendência](/cloud/node_configuration#history-tab)
  - Agendar [manutenção](/cloud/node_configuration#maintenance-tab)

- **Administrador** – possui todas as permissões do Usuário e também pode realizar ações que **podem gerar custos**, por exemplo:
  - Criar e restaurar [backups](/cloud/node_configuration#backups-tab)
  - [Atualizar ou rebaixar](/cloud/node_configuration#upgrade-tab) recursos do nó (nível de computação e tamanho do disco)
  - Cancelar assinaturas

- **Proprietário** – tem controle total sobre a organização. Além de todas as permissões do Administrador, o Proprietário pode:
  - [Criar e destruir](/cloud/node_configuration) nós
  - Adicionar ou remover Usuários e Administradores
  - Renomear ou deletar a organização
  - Gerenciar detalhes de cobrança

::: noteimportant
O método de pagamento do Proprietário é cobrado por todos os serviços. Se for necessária a confirmação bancária, o Proprietário deve autorizar a transação, mesmo que tenha sido iniciada por um Administrador.
:::

O usuário convidado será adicionado com status *Pendente*.  
Você pode revogar o convite ou reenviá-lo (o reenvio está disponível a cada 10 minutos — o botão ficará desabilitado se esse limite for atingido).

![](../../assets/en/cloud/quickstart/pending_invitation.png){width="600"}

[comment]: # ({/13218e8e-a06c0f19})

[comment]: # ({73a6d843-42efd3cb})
## Adicionando usuários aos nós

Para adicionar o usuário ao nó:

1. Acesse a aba *Nós*.
2. Clique em *Conceder acesso*.
3. Selecione um usuário [adicionado à organização](#adding-users-to-organizations) no menu suspenso.
4. Clique em *Conceder acesso*.

![](../../assets/en/cloud/quickstart/nodes_tab.png){width="600"}

Como alternativa, você pode conceder acesso na janela [*Configuração do nó*](/cloud/node_configuration):

1. Clique no botão de configurações ![](../../assets/en/cloud/quickstart/organization_management_button.png){width="30"}.
2. Selecione *Adicionar usuário*.
3. Selecione um usuário e clique em *Conceder acesso*.

Os usuários convidados devem aceitar o convite criando uma conta no Zabbix Cloud usando o mesmo endereço de e-mail para onde o convite foi enviado.
Se o usuário já tiver uma conta no Zabbix Cloud com esse e-mail, ele deverá efetuar login e confirmar o convite.
Os convites são vinculados a um endereço de e-mail específico e não podem ser aceitos de uma conta diferente.

[comment]: # ({/73a6d843-42efd3cb})
