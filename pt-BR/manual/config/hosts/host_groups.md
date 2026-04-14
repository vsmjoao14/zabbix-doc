[comment]: # ({4453b06d-578d700f})
# 2 Configurando um grupo de hosts

[comment]: # ({/4453b06d-578d700f})

[comment]: # ({2f167fa8-9a84e867})
#### Visão geral

Os grupos de hosts são usados para o agrupamento lógico de hosts e para atribuir permissões de usuário a eles.

Cada host deve ter pelo menos um grupo de hosts atribuído. Um host pode pertencer a vários grupos de hosts, e cada grupo de hosts pode conter vários hosts.

Observe que no Zabbix, todas as permissões são baseadas em grupos: [grupos de usuários](/manual/config/users_and_usergroups), grupos de hosts e [grupos de templates](/manual/config/templates/template_groups). Portanto, mesmo que um único usuário precise de acesso a um único host, isso é concedido adicionando o usuário a um grupo de usuários que tenha permissão para acessar o grupo de hosts que contém esse host.

[comment]: # ({/2f167fa8-9a84e867})

[comment]: # ({1c9b408f-bcd1d188})
#### Configuração

::: noteimportant
Somente usuários Super admin podem criar grupos de hosts.
:::

Existem duas opções para criar um grupo de hosts no frontend do Zabbix.

**Opção um**:

-   Vá para: *Coleta de dados* → *Grupos de hosts*
-   Clique em *Criar grupo de hosts* no canto superior direito da tela
-   Insira o nome do grupo no formulário

![](../../../../assets/en/manual/config/host_group.png)

**Opção dois**: ao [configurar um host](/manual/config/hosts/host#configuration), insira um nome de grupo inexistente no campo de entrada *Grupos de hosts*.

Depois que o grupo de hosts for criado, você pode clicar no nome do grupo na lista em *Coleta de dados* → *Grupos de hosts* para editar o nome do grupo, clonar o grupo ou excluir o grupo.

Excluir um grupo de hosts exclui apenas o grupo lógico, não os hosts do grupo. Não é possível excluir um grupo de hosts que seja o único grupo de qualquer host existente.

[comment]: # ({/1c9b408f-bcd1d188})

[comment]: # ({b4df5b4c-3e804116})
#### Criando subgrupos de hosts

Um subgrupo de host (ou grupo de host aninhado) é um filho do grupo de host pai que o contém.

Um subgrupo é criado usando a barra '/' no campo de entrada do nome do grupo para denotar sua relação com o(s) grupo(s) pai(s). Por exemplo:

-   inserir `Europe/Latvia` cria o subgrupo `Europe/Latvia` do grupo pai `Europe`.
-   inserir `Europe/Latvia/Riga/Zabbix servers` cria o respectivo subgrupo dentro dos grupos pai aninhados `Europe`, `Europe/Latvia`, `Europe/Latvia/Riga`.

Ao criar um subgrupo, não é permitido usar barras no início ou no final, nem várias barras seguidas. Não há suporte para escape de '/'.

Não é necessário criar nenhum grupo de host pai antes de criar um subgrupo. Você pode escolher se deseja começar criando um subgrupo (por exemplo, `Europe/Latvia`) ou qualquer grupo de host pai (em nosso exemplo, `Europe`). Se você começar criando um subgrupo, o(s) grupo(s) de host pai **não** será(ão) criado(s) automaticamente.

[comment]: # ({/b4df5b4c-3e804116})

[comment]: # ({141fdae3-109d2088})
##### Permissões para grupos de hosts

-   Ao criar um subgrupo para um grupo de hosts pai existente (por exemplo, criar `Europe/Latvia` quando `Europe` já existe), as permissões do [grupo de usuários](/manual/config/users_and_usergroups/usergroup) para o subgrupo são herdadas do pai.
-   Ao criar um grupo de hosts pai para um subgrupo existente (por exemplo, criar `Europe` quando `Europe/Latvia` já existe), nenhuma permissão para o pai é definida.

Ao editar qualquer grupo de hosts, você também pode definir uma opção adicional, *Aplicar permissões e filtros de tags a todos os subgrupos*.

![](../../../../assets/en/manual/config/host_group2.png)

Marcar esta caixa de seleção e clicar em *Atualizar* aplicará o mesmo nível de permissões e filtros de tags a todos os subgrupos atuais e futuros do grupo de hosts que está sendo editado.

Portanto, se algum grupo de usuários recebeu diferentes [permissões](/manual/config/users_and_usergroups/usergroup#configuration) para os subgrupos do grupo de hosts que está sendo editado, marcar a caixa de seleção concederá a todos os subgrupos atuais e futuros as mesmas permissões de usuário e permissões baseadas em tags que o grupo que está sendo editado.

Observe que esta opção não é salva no banco de dados e substituirá as permissões existentes. Quaisquer alterações feitas por meio desta opção só podem ser revertidas manualmente.

[comment]: # ({/141fdae3-109d2088})
