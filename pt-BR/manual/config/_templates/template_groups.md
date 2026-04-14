[comment]: # ({9a868169-cb03a7a6})
# 2 Configurando um grupo de templates

[comment]: # ({/9a868169-cb03a7a6})

[comment]: # ({518adf5c-ef479027})
#### Visão geral

Os grupos de templates são usados para o agrupamento lógico de templates e para atribuir permissões de usuário a eles.

Cada template deve ter pelo menos um grupo de template atribuído. Um template pode pertencer a vários grupos de templates, e cada grupo de templates pode conter vários templates.

Observe que no Zabbix todas as permissões são baseadas em grupos: [grupos de usuários](/manual/config/users_and_usergroups), [grupos de hosts](/manual/config/hosts/host_groups) e grupos de templates. Portanto, mesmo que um único usuário precise de acesso a um único template, isso é concedido adicionando o usuário a um grupo de usuários que tenha permissão para acessar o grupo de templates que contém esse template.

[comment]: # ({/518adf5c-ef479027})

[comment]: # ({bda1b167-8ee48ad1})
#### Configuração

::: noteimportant
Apenas usuários Super admin podem criar grupos de template.
:::

Existem duas opções para criar um grupo de template no frontend do Zabbix.

**Opção um**:

-   Vá para: *Coleta de dados → Grupos de template*
-   Clique em *Criar grupo de template* no canto superior direito da tela
-   Insira o nome do grupo no formulário

![](../../../../assets/en/manual/config/template_group.png)

**Opção dois**: ao [configurar um template](/manual/config/templates/template#creating-a-template), insira um nome de grupo inexistente no campo de entrada *Grupos de template*.

Depois que o grupo de template for criado, você pode clicar no nome do template na lista em *Coleta de dados* → *Grupos de template* para editar o nome do grupo, clonar o grupo ou excluir o grupo.

Excluir um grupo de template exclui apenas o grupo lógico, não os templates do grupo. Não é possível excluir um grupo de template que seja o único grupo de qualquer template existente.

[comment]: # ({/bda1b167-8ee48ad1})

[comment]: # ({f9e01fdc-cd4e378d})
#### Criando subgrupos de template

Um subgrupo de template (ou grupo de template aninhado) é um filho do grupo de template pai que o contém.

Um subgrupo é criado usando a barra '/' no campo de entrada do nome do grupo para denotar sua relação com o(s) grupo(s) pai(s). Por exemplo:

-   inserir `Servidores Linux/Bancos de dados` cria o subgrupo `Servidores Linux/Bancos de dados` do grupo pai `Servidores Linux`.
-   inserir `Servidores Linux/Bancos de dados/MySQL/Tokyo` cria o respectivo subgrupo dentro dos grupos pais aninhados `Servidores Linux`, `Servidores Linux/Bancos de dados`, `Servidores Linux/Bancos de dados/MySQL`.

Ao criar um subgrupo, não é permitido usar barras no início ou no final, nem várias barras seguidas. Não há suporte para escape de '/'.

Não é necessário criar nenhum grupo de template pai antes de criar um subgrupo. Você pode escolher se deseja começar criando um subgrupo (por exemplo, `Servidores Linux/Bancos de dados`) ou qualquer grupo de template pai (em nosso exemplo, `Servidores Linux`). Se você começar criando um subgrupo, o(s) grupo(s) de template pai **não** será(ão) criado(s) automaticamente.

[comment]: # ({/f9e01fdc-cd4e378d})

[comment]: # ({79781907-deba6570})
##### Permissões para grupos de templates

-   Ao criar um subgrupo para um grupo de template pai existente (por exemplo, criar `Linux servers/Databases` quando `Linux servers` já existe), as permissões do [grupo de usuários](/manual/config/users_and_usergroups/usergroup) para o subgrupo são herdadas do pai.
-   Ao criar um grupo de template pai para um subgrupo existente (por exemplo, criar `Linux servers` quando `Linux servers/Databases` já existe), nenhuma permissão para o pai é definida.

Ao editar qualquer grupo de template, você também pode definir uma opção adicional, *Aplicar permissões a todos os subgrupos*.

![](../../../../assets/en/manual/config/template_group2.png)

Marcar esta caixa de seleção e clicar em *Atualizar* aplicará o mesmo nível de permissões a todos os subgrupos atuais e futuros do grupo de template que está sendo editado.

Portanto, se algum grupo de usuários recebeu diferentes [permissões](/manual/config/users_and_usergroups/usergroup#configuration) para os subgrupos do grupo de template que está sendo editado, marcar a caixa de seleção concederá a todos os subgrupos atuais e futuros as mesmas permissões de usuário que o grupo que está sendo editado.

Observe que esta opção não é salva no banco de dados e substituirá as permissões existentes. Quaisquer alterações feitas por meio desta opção só podem ser revertidas manualmente.

[comment]: # ({/79781907-deba6570})
