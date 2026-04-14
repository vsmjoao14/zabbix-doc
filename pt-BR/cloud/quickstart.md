[comment]: # aside: 1

[comment]: # ({947eca6c-d91fb57d})
# Implantar o Zabbix na nuvem

[comment]: # ({/947eca6c-d91fb57d})

[comment]: # ({18ca747c-9c880c53})
Para iniciar o Zabbix na nuvem, siga este processo:

- Faça login ou cadastre-se em [cloud.zabbix.com](https://cloud.zabbix.com/site/sign-up)
- Crie um nó na nuvem
- Comece a usar o Zabbix na nuvem

#### Faça login ou cadastre-se

Você pode fazer login em [cloud.zabbix.com](https://cloud.zabbix.com/site/sign-up) com uma conta existente do Google, GitHub ou Microsoft.

Como alternativa, acesse a página de [cadastro](https://cloud.zabbix.com/site/sign-up) para se registrar.

![](../../assets/en/cloud/quickstart/cloud_signup.png){width="500"}

Após o cadastro, você receberá uma confirmação da sua nova conta por e-mail.

Acesse [cloud.zabbix.com](https://cloud.zabbix.com) para fazer login. Você será solicitado a informar uma senha de uso único ao fazer login. Essa senha será enviada para você por e-mail.

#### Criar nó na nuvem

Um nó na nuvem é uma instância do Zabbix, baseada na nuvem. Inclui o Zabbix server, o banco de dados e o frontend web.

Ao fazer login, você verá que uma [organização](#organization-management) *Privada* já existe por padrão para sua conta. Você pode renomear a organização padrão posteriormente.

Clique em *Criar Novo Nó*. Um formulário de configuração do nó será aberto.

![](../../assets/en/cloud/quickstart/cloud_node_new.png){width="500"}

|Parâmetro|Descrição|
|--|--------|
|*Nome*|Selecione um nome de nó exclusivo.<br>O nome do nó forma uma URL exclusiva para o server/frontend na nuvem, no formato `<seu-nome>.zabbix.cloud`.|
|*Região*|Selecione a localização do data center mais próxima para obter a menor latência de rede.|
|*Computação*|Selecione o poder de computação para o nó.<br>Para determinar qual nível de recursos você precisa, consulte os [detalhes de preços](https://www.zabbix.com/cloud#pricing). Você sempre pode fazer upgrade depois, se precisar de mais poder. Um método de cobrança será necessário antes de criar um nó que não seja de avaliação. Adicione as informações de cobrança pelo menu *Cobrança*.<br>Está disponível um **teste gratuito** de 5 dias para experimentar um nó do tipo *Nano*. Você não será cobrado durante o período de avaliação, mas, assim que ele terminar, seu nó será removido se não for convertido em um nó pago.|
|*Tamanho do disco*|O controle deslizante é definido por padrão para um mínimo recomendado com base no tipo.<br>Aumente se você armazenar grandes volumes de histórico ou tendências. Esteja ciente de que discos maiores geram custos mensais mais altos e que você não pode reduzir um disco por conta própria—será necessário entrar em contato com o suporte para reduzi-lo.|

Após preencher o formulário, clique em *Criar Novo Nó*. Enquanto o nó está sendo inicializado, uma mensagem correspondente é exibida e o nó já aparece em Organizações.

![](../../assets/en/cloud/quickstart/cloud_node_starting.png){width="400"}

![](../../assets/en/cloud/quickstart/cloud_node_initializing.png){width="500"}

[comment]: # ({/18ca747c-9c880c53})

[comment]: # ({b580db7b-b62ff46b})
#### Comece a usar o Zabbix

![](../../assets/en/cloud/quickstart/cloud_node_running.png){width="400"}

Quando o status do nó mudar de *Inicializando* para *Em execução*, você poderá fazer login no frontend do Zabbix.

Para acessar a senha inicial do frontend, clique no nó criado.

Você será direcionado para as [configurações](/cloud/node_configuration) do nó (visão geral, filtros de acesso, criptografia, backups, etc.). Em **Informações de conexão**, clique em *Configurações de senha* e selecione *Copiar senha inicial* no menu suspenso.

![](../../assets/en/cloud/quickstart/cloud_node_password.png){width="500"}

Clique na URL do frontend para abrir o frontend do Zabbix (`us-east-01.zabbix.cloud`).

![](../../assets/en/cloud/quickstart/cloud_frontend_login.png){width="500"}

Faça login usando as seguintes credenciais:

-   *Nome de usuário* - `Admin`
-   *Senha* - forneça a senha inicial (por exemplo, HzTG9t7Y)

Para começar a monitorar, você precisa definir [filtros de acesso](/cloud/node_configuration#access-filters-tab) - endereço ou endereços IP que têm permissão para se conectar ao Zabbix cloud server. Pelo menos um deve ser definido.

[comment]: # ({/b580db7b-b62ff46b})

[comment]: # ({81450461-9c703d36})
#### Gerenciamento de organização

Uma organização é um contêiner para um ou mais nós.
As organizações também ajudam você a estruturar seus recursos e delegar responsabilidades, como:

-   Gerenciamento de nós
-   Cobrança

Ao fazer login no Zabbix Cloud, a página *Todas as organizações* é exibida.
Por padrão, uma organização privada é criada para sua conta.

![](../../assets/en/cloud/quickstart/all_organizations.png){width="500"}

Como proprietário desta organização, você pode gerenciar usuários, administradores, nós e o nome da organização.
Clique no botão de configurações ![](../../assets/en/cloud/quickstart/organization_management_button.png){width="30"} para acessar as opções de gerenciamento.

[comment]: # ({/81450461-9c703d36})
