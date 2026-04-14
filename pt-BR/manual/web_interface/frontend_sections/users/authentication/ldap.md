[comment]: # ({9b3e99c3-64e71448})
# 2 LDAP

[comment]: # ({/9b3e99c3-64e71448})

[comment]: # ({d8164d18-28a1e9c5})
#### Visão geral

A [autenticação](/manual/web_interface/frontend_sections/users/authentication) LDAP externa pode ser usada para verificar nomes de usuário e senhas.

A autenticação LDAP do Zabbix funciona pelo menos com Microsoft Active Directory e OpenLDAP.

Se apenas o login LDAP estiver configurado, o usuário também deve existir no Zabbix, no entanto, sua senha do Zabbix não será usada.
Se a autenticação for bem-sucedida, o Zabbix corresponderá um nome de usuário local com o atributo de nome de usuário retornado pelo LDAP.

[comment]: # ({/d8164d18-28a1e9c5})

[comment]: # ({fffd400f-3654e16b})
#### Provisionamento de usuários

É possível configurar o **provisionamento de usuários** JIT (just-in-time) para usuários LDAP.
Nesse caso, não é necessário que um usuário já exista no Zabbix.
A conta do usuário pode ser criada quando o usuário faz login no Zabbix pela primeira vez.

Quando um usuário LDAP insere seu login e senha LDAP, o Zabbix verifica o servidor LDAP *padrão* para saber se esse usuário existe.
Se o usuário existir e ainda não tiver uma conta no Zabbix, um novo usuário é criado no Zabbix e o usuário pode fazer login.

Um usuário criado via provisionamento JIT é associado ao servidor LDAP (diretório) que está definido como padrão no momento da criação.
Alterar o servidor LDAP padrão posteriormente não altera ou atualiza o servidor LDAP vinculado aos usuários que já foram provisionados.

:::noteimportant
Se o provisionamento JIT estiver habilitado, um grupo de usuários para usuários desprovisionados deve ser especificado na aba *Autenticação*.
:::

O provisionamento JIT também permite atualizar contas de usuários provisionadas com base em alterações no LDAP.
Por exemplo, se um usuário for movido de um grupo LDAP para outro, o usuário também será movido de um grupo para outro no Zabbix; se um usuário for removido de um grupo LDAP, o usuário também será removido do grupo no Zabbix e, se não pertencer a nenhum outro grupo, adicionado ao grupo de usuários para usuários desprovisionados.
As contas de usuários provisionadas são atualizadas com base no [período de provisionamento](#configuration) configurado ou quando o usuário faz login no Zabbix.

Observe que o provisionamento em segundo plano é feito pelo frontend do Zabbix quando o usuário está interagindo com ele ou pelo menos tem uma página do frontend aberta no navegador.
Não há processos de segundo plano dedicados para provisionar usuários.

O LDAP suporta três maneiras de se conectar ao diretório para autenticação e pesquisas:

-   Conexão anônima — nenhum *Bind DN* / *Bind password* é fornecido e o servidor LDAP permite consultas anônimas.
-   Usuário de conexão dedicado (conta de serviço) — uma conta LDAP específica é definida em *Bind DN* / *Bind password* e é usada pelo Zabbix para pesquisa e provisionamento.
Esta é a opção recomendada e mais flexível porque o Zabbix pode realizar pesquisas e provisionamento em segundo plano sem as credenciais do usuário final.
-   Conexão direta do usuário — o Zabbix realiza a conexão usando as credenciais que o usuário insere no login (nenhum *Bind DN* / *Bind password* configurado); isso é configurado incluindo um placeholder como `uid=%{user}` no Base DN.
Neste modo, o Zabbix só tem acesso à senha do usuário durante o login interativo.
Como resultado, ações de provisionamento que exigem autenticação no LDAP fora da sessão de login do usuário (por exemplo, usando o botão [*Provisionar agora*](/manual/web_interface/frontend_sections/users/user_list#mass-editing-options) ou executando o provisionamento em segundo plano quando o usuário não está logado ativamente) não podem autenticar e, portanto, não funcionarão.
O provisionamento e as atualizações para a conexão direta do usuário acontecem apenas no momento em que o usuário faz login.

[comment]: # ({/fffd400f-3654e16b})

[comment]: # ({df61670c-c7234b3e})
#### Vários servidores

Vários servidores LDAP podem ser definidos, se necessário.
Por exemplo, um servidor diferente pode ser usado para autenticar um grupo de usuários diferente.
Uma vez que os servidores LDAP estejam configurados, na configuração do [grupo de usuários](/manual/config/users_and_usergroups/usergroup#configuration) torna-se possível selecionar o servidor LDAP necessário para o respectivo grupo de usuários.

Se um usuário estiver em vários grupos de usuários e vários servidores LDAP, o primeiro servidor na lista de servidores LDAP ordenados por nome em ordem crescente será usado para autenticação.

[comment]: # ({/df61670c-c7234b3e})

[comment]: # ({4f56263d-e085db50})
#### Configuração

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_ldap.png)

Parâmetros de configuração:

|Parâmetro|Descrição|
|--|--------|
|*Habilitar autenticação LDAP*|Marque a caixa de seleção para habilitar a autenticação LDAP.|
|*Habilitar provisionamento JIT*|Marque a caixa de seleção para habilitar o provisionamento JIT.|
|*Servidores*|Clique em *Adicionar* para configurar um servidor LDAP (veja [Configuração do servidor LDAP](#ldap-server-configuration) abaixo).|
|*Login com diferenciação de maiúsculas/minúsculas*|Desmarque a caixa de seleção para desabilitar o login com diferenciação de maiúsculas/minúsculas para nomes de usuário (habilitado por padrão).<br>Desabilitar o login com diferenciação de maiúsculas/minúsculas permite, por exemplo, fazer login como "admin" mesmo que o usuário do Zabbix seja "Admin" ou "ADMIN".<br>Observe que, se o login com diferenciação de maiúsculas/minúsculas estiver desabilitado e houver vários usuários do Zabbix com nomes de usuário semelhantes (por exemplo, Admin e admin), o login para esses usuários sempre será negado com a seguinte mensagem de erro: "Falha na autenticação: as credenciais fornecidas não são exclusivas."|
|*Período de provisionamento*|Defina o período de provisionamento, ou seja, com que frequência o usuário logado será provisionado enquanto estiver trabalhando com o frontend.|

[comment]: # ({/4f56263d-e085db50})

[comment]: # ({38568a3e-9c2f07ee})
#### Configuração do servidor LDAP

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_ldap_server.png)

Parâmetros de configuração do servidor LDAP:

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Nome do servidor LDAP na configuração do Zabbix.|
|*Host*|Nome do host, IP ou URI do servidor LDAP. Exemplos: ldap.example.com, 127.0.0.1, ldap://ldap.example.com<br>Para servidor LDAP seguro, use o protocolo *ldaps* e o nome do host. Exemplo: ldaps://ldap.example.com<br>Com OpenLDAP 2.x.x e posterior, pode-se usar um URI LDAP completo no formato ldap://hostname:port ou ldaps://hostname:port.|
|*Porta*|Porta do servidor LDAP. O padrão é 389.<br>Para conexão LDAP segura, normalmente o número da porta é 636.<br>Não é usada ao utilizar URIs LDAP completas.|
|*Base DN*|Caminho base para contas de usuário no servidor LDAP:<br>ou=Users,ou=system (para OpenLDAP),<br>DC=company,DC=com (para Microsoft Active Directory)<br> uid=%{user},dc=example,dc=com (para binding direto do usuário, veja a observação abaixo)|
|*Atributo de pesquisa*|Atributo da conta LDAP usado para pesquisa:<br>uid (para OpenLDAP),<br>sAMAccountName (para Microsoft Active Directory)|
|*Bind DN*|Conta LDAP para binding e pesquisa no servidor LDAP, exemplos:<br>uid=ldap\_search,ou=system (para OpenLDAP),<br>CN=ldap\_search,OU=user\_group,DC=company,DC=com (para Microsoft Active Directory)<br>O binding anônimo também é suportado. Observe que o binding anônimo potencialmente expõe a configuração do domínio para usuários não autorizados (informações sobre usuários, computadores, servidores, grupos, serviços, etc.). Por motivos de segurança, desabilite binds anônimos nos hosts LDAP e use acesso autenticado.|
|*Senha de binding*|Senha LDAP da conta para binding e pesquisa no servidor LDAP.|
|*Descrição*|Descrição do servidor LDAP.|
|*Configurar provisionamento JIT*|Marque esta caixa para exibir opções relacionadas ao provisionamento JIT.|
|*Configuração de grupo*|Selecione o método de configuração de grupo:<br>**memberOf** - pesquisando usuários e seu atributo de associação a grupo<br>**groupOfNames** - pesquisando grupos através do atributo member<br>Observe que memberOf é preferível por ser mais rápido; use groupOfNames se seu servidor LDAP não suportar `memberOf` ou se for necessário filtrar grupos.|
|*Atributo de nome do grupo*|Especifique o atributo para obter o nome do grupo de todos os objetos no atributo `memberOf` (veja o campo *Atributo de associação a grupo do usuário*)<br>O nome do grupo é necessário para o mapeamento de grupos de usuários.|
|*Atributo de associação a grupo do usuário*|Especifique o atributo que contém informações sobre os grupos aos quais o usuário pertence (por exemplo, `memberOf`).<br>Por exemplo, o atributo memberOf pode conter informações como: `memberOf=cn=zabbix-admin,ou=Groups,dc=example,dc=com`<br>Este campo está disponível apenas para o método memberOf.|
|*Atributo de nome do usuário*|Especifique o atributo que contém o primeiro nome do usuário.|
|*Atributo de sobrenome do usuário*|Especifique o atributo que contém o sobrenome do usuário.|
|*Mapeamento de grupo de usuários*|Mapeie um padrão de grupo de usuários LDAP para grupo de usuários e função de usuário do Zabbix.<br>Isto é necessário para determinar qual grupo/função de usuário o usuário provisionado receberá no Zabbix.<br>Clique em *Adicionar* para adicionar um mapeamento.<br>O campo *Padrão de grupo LDAP* suporta curingas. O nome do grupo deve corresponder a um grupo existente.<br>Se um usuário LDAP corresponder a vários grupos de usuários do Zabbix, o usuário se tornará membro de todos eles.<br>Se um usuário corresponder a várias funções de usuário do Zabbix, o usuário receberá aquela com o maior nível de permissão entre elas.|
|*Mapeamento de tipo de mídia*|Mapeie os atributos de [mídia](/manual/config/notifications/media) LDAP do usuário (por exemplo, e-mail) para mídia de usuário do Zabbix para envio de notificações (o valor do atributo é usado como o campo [*Enviar para*](/manual/config/notifications/media#user-media) da mídia).|
|*Configuração avançada*|Clique no rótulo *Configuração avançada* para exibir opções de configuração avançada (veja abaixo).|
|*StartTLS*|Marque a caixa para usar a operação StartTLS ao conectar-se ao servidor LDAP. A conexão falhará se o servidor não suportar StartTLS.<br>StartTLS não pode ser usado com servidores que usam o protocolo *ldaps*.|
|*Filtro de pesquisa*|Defina uma string personalizada ao autenticar um usuário no LDAP. Os seguintes placeholders são suportados:<br>`%{attr}` - nome do atributo de pesquisa (uid, sAMAccountName)<br>`%{user}` - valor do nome de usuário a ser autenticado<br>Por exemplo, para realizar uma pesquisa case-sensitive em um ambiente LDAP ou Microsoft Active Directory case-insensitive, a string pode ser definida da seguinte forma:<br>`(%{attr}:caseExactMatch:=%{user})`.<br>Se o filtro não for personalizado, o LDAP usará o padrão: `(%{attr}=%{user})`.|

::: noteclassic
Para configurar um servidor LDAP para **binding direto do usuário**, adicione um atributo uid=%{user} ao parâmetro *Base DN* (por exemplo, *uid=%{user},dc=example,dc=com*) e deixe os parâmetros *BindDN* e *Senha de binding* em branco.
Ao autenticar, o placeholder %{user} será substituído pelo nome de usuário inserido durante o login.<br>
Com o binding direto do usuário, o Zabbix só tem acesso às credenciais do usuário durante o login interativo.
Portanto, tarefas de provisionamento que operam sem login interativo (por exemplo, o botão *Provisionar agora* ou o método de API [`user.provision`](/manual/api/reference/user/provision)) ignorarão usuários que se autenticam usando binding direto, pois o Zabbix não pode fazer o binding em nome deles.
Use binding anônimo ou um usuário dedicado (conta de serviço) se precisar que o provisionamento e as pesquisas LDAP funcionem a partir do frontend sem exigir que o usuário final esteja logado.
:::

Os seguintes campos são específicos para "groupOfNames" como método de *Configuração de grupo*:

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_ldap_server2.png)

|Parâmetro|Descrição|
|--|--------|
|*Base DN do grupo*|Caminho base para os grupos no servidor LDAP.|
|*Atributo de nome do grupo*|Especifique o atributo para obter o nome do grupo no caminho base especificado para grupos.<br>O nome do grupo é necessário para o mapeamento de grupos de usuários.|
|*Atributo de membro do grupo*|Especifique o atributo que contém informações sobre os membros do grupo no LDAP (por exemplo, `member`).|
|*Atributo de referência*|Especifique o atributo de referência para o filtro de grupo (veja o campo *Filtro de grupo*).<br>Depois, use `%{ref}` no filtro de grupo para obter valores para o atributo especificado aqui.|
|*Filtro de grupo*|Especifique o filtro para recuperar o grupo do qual o usuário é membro.<br>Por exemplo, `(member=uid=%{ref},ou=Users,dc=example,dc=com)` corresponderá ao "User1" se o atributo member do grupo for `uid=User1,ou=Users,dc=example,dc=com` e retornará o grupo do qual "User1" é membro.|

::: notewarning
Em caso de problemas com certificados, para fazer uma conexão LDAP segura (ldaps) funcionar, pode ser necessário adicionar uma linha `TLS_REQCERT allow` ao arquivo de configuração /etc/openldap/ldap.conf.
Isso pode diminuir a segurança da conexão com o catálogo LDAP.
:::

::: notetip
Recomenda-se criar uma conta LDAP separada (*Bind DN*) para realizar binding e pesquisa no servidor LDAP com privilégios mínimos no LDAP, em vez de usar contas de usuários reais (usadas para login no frontend do Zabbix).<br>
Essa abordagem oferece mais segurança e não exige alteração da *Senha de binding* quando o usuário altera sua própria senha no servidor LDAP.<br>
Na tabela acima, é o nome da conta *ldap\_search*.
:::

[comment]: # ({/38568a3e-9c2f07ee})

[comment]: # ({6b688a6e-5c3e92b7})
##### Testando o acesso

O botão *Testar* permite testar o acesso do usuário:

|Parâmetro|Descrição|
|--|--------|
|*Login*|Nome de usuário LDAP a ser testado (preenchido com o nome de usuário atual do frontend do Zabbix). Este nome de usuário deve existir no servidor LDAP.<br>O Zabbix não ativará a autenticação LDAP se não for possível autenticar o usuário de teste.|
|*Senha do usuário*|Senha do usuário LDAP a ser testada.|

[comment]: # ({/6b688a6e-5c3e92b7})
