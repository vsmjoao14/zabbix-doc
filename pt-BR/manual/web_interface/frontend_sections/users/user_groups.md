[comment]: # ({36ca9900-0948f764})
# 1 Grupos de usuários

[comment]: # ({/36ca9900-0948f764})

[comment]: # ({cedd4afb-670f12ed})
#### Visão geral

Na seção *Usuários → Grupos de usuários*, os grupos de usuários do sistema são mantidos.

[comment]: # ({/cedd4afb-670f12ed})

[comment]: # ({9c721ef5-563be9f1})
#### Grupos de usuários

Uma lista dos grupos de usuários existentes com seus detalhes é exibida.

![](../../../../../assets/en/manual/web_interface/user_groups0.png){width="600"}

Dados exibidos:

|Coluna|Descrição|
|--|--------|
|*Nome*|Nome do grupo de usuários. Clicar no nome do grupo de usuários abre o [formulário de configuração](/manual/config/users_and_usergroups/usergroup#configuration) do grupo.|
|*\#*|O número de usuários no grupo. Clicar em *Usuários* exibirá os respectivos usuários filtrados na lista de usuários.|
|*Membros*|Nomes de usuário dos usuários individuais no grupo (com nome e sobrenome entre parênteses). Clicar no nome de usuário abrirá o formulário de configuração do usuário. Usuários de grupos desabilitados são exibidos em vermelho.|
|*Acesso ao frontend*|O nível de acesso ao frontend é exibido:<br>**Padrão do sistema** - os usuários são autenticados pelo Zabbix, LDAP ou HTTP (dependendo do método de [autenticação](authentication) definido globalmente);<br>**Interno** - os usuários são autenticados pelo Zabbix; ignorado se a autenticação HTTP for o padrão global;<br>**LDAP** - os usuários são autenticados pelo LDAP; ignorado se a autenticação HTTP for o padrão global;<br>**Desabilitado** - o acesso ao frontend do Zabbix é proibido para este grupo.<br>Clicando no nível atual, você pode alterá-lo.|
|*Modo de depuração*|O status do [modo de depuração](/manual/web_interface/debug_mode) é exibido - *Habilitado* ou *Desabilitado*. Clicando no status, você pode alterá-lo.|
|*Status*|O status do grupo de usuários é exibido - *Habilitado* ou *Desabilitado*. Clicando no status, você pode alterá-lo.|

Para configurar um novo grupo de usuários, clique no botão *Criar grupo de usuários*
no canto superior direito.

[comment]: # ({/9c721ef5-563be9f1})

[comment]: # ({5cf9e877-5cf9e877})
##### Opções de edição em massa

Os botões abaixo da lista oferecem algumas opções de edição em massa:

- *Ativar* - altera o status do grupo de usuários para *Ativado*
- *Desativar* - altera o status do grupo de usuários para *Desativado*
- *Ativar modo de depuração* - ativar o modo de depuração para os grupos de usuários
- *Desabilitar o modo de depuração* - desabilite o modo de depuração para os grupos de usuários
- *Excluir* - exclui os grupos de usuários

Para usar essas opções, marque as caixas de seleção antes do respectivo usuário
grupos e, em seguida, clique no botão necessário.

[comment]: # ({/5cf9e877-5cf9e877})

[comment]: # ({17694202-17694202})
##### Usando filtro

Você pode usar o filtro para exibir apenas os grupos de usuários que você está
interesse. Para um melhor desempenho de pesquisa, os dados são pesquisados com
macros não resolvidas.

O link *Filtro* está disponível acima da lista de grupos de usuários. Se você
clique nele, um filtro fica disponível onde você pode filtrar grupos de usuários
por nome e status.

![](../../../../../assets/en/manual/web_interface/user_groups_filter1.png){width="600"}

[comment]: # ({/17694202-17694202})
