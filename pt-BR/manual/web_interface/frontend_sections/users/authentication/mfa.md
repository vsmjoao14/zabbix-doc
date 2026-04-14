[comment]: # ({2c375a51-3adc7e87})
# 4 MFA

[comment]: # ({/2c375a51-3adc7e87})

[comment]: # ({6a8e85c2-352c24e6})
#### Visão geral

A [autenticação](/manual/web_interface/frontend_sections/users/authentication) multifator (MFA) pode ser usada para acessar o Zabbix, fornecendo uma camada adicional de segurança além de apenas um nome de usuário e senha.

Com o MFA, o usuário deve existir no Zabbix, deve fornecer as credenciais do Zabbix ao fazer login e também deve provar sua identidade por outros meios, geralmente um código gerado por um aplicativo autenticador no telefone do usuário.

Vários métodos de MFA estão disponíveis, permitindo que os usuários escolham a opção que melhor se adapta aos seus requisitos de segurança e preferências.
Esses métodos são Senha Única Baseada em Tempo (TOTP) e Duo Universal Prompt.

[comment]: # ({/6a8e85c2-352c24e6})

[comment]: # ({f04e9843-d741fb01})
#### Configuração

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_mfa.png){width="600"}

Parâmetros de configuração:

|Parâmetro|Descrição|
|--|--------|
|*Habilitar autenticação multifator*|Marque a caixa de seleção para habilitar a autenticação multifator.|
|*Métodos*|Clique em *Adicionar* para configurar um método MFA (veja [configuração do método](#method-configuration) abaixo).|

[comment]: # ({/f04e9843-d741fb01})

[comment]: # ({98143b87-3bef8b26})
#### Configuração do método

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_mfa_method.png)

Parâmetros de configuração do método:

|Parâmetro|Descrição|
|--|--------|
|*Tipo*|Selecione o tipo de método MFA:<br>**TOTP** - use um aplicativo autenticador para gerar senhas únicas baseadas em tempo;<br>**Duo Universal Prompt** - use o serviço de autenticação [Duo](https://duo.com/) para fornecer autenticação multifator.|
|*Nome*|Digite um nome que será exibido como o nome da conta para todos os usuários MFA nos aplicativos autenticadores (por exemplo, "Zabbix").|
|*Função hash*|Selecione a função hash (SHA-1, SHA-256 ou SHA-512) para gerar códigos TOTP.<br> Este parâmetro está disponível se o tipo de método MFA estiver definido como "TOTP".<br> Observe que escolher SHA-256 ou SHA-512 pode limitar significativamente a compatibilidade, pois muitos aplicativos atualmente não suportam essas funções.|
|*Comprimento do código*|Selecione o comprimento do código de verificação (6 ou 8).<br>Este parâmetro está disponível se o tipo de método MFA estiver definido como "TOTP".|
|*Hostname da API*|Digite o hostname da API fornecido pelo serviço de autenticação Duo.<br>Este parâmetro está disponível se o tipo de método MFA estiver definido como "Duo Universal Prompt".|
|*ID do cliente*|Digite o ID do cliente fornecido pelo serviço de autenticação Duo.<br>Este parâmetro está disponível se o tipo de método MFA estiver definido como "Duo Universal Prompt".|
|*Segredo do cliente*|Digite o segredo do cliente fornecido pelo serviço de autenticação Duo.<br>Este parâmetro está disponível se o tipo de método MFA estiver definido como "Duo Universal Prompt".|

[comment]: # ({/98143b87-3bef8b26})

[comment]: # ({ac310d8e-5ec7e5fc})
#### Exemplos de configuração

Esta seção fornece exemplos de configuração de MFA usando [Senha Única Baseada em Tempo](#totp) (TOTP) e [Duo Universal Prompt](#duo-universal-prompt).

[comment]: # ({/ac310d8e-5ec7e5fc})

[comment]: # ({75470f00-618ca622})
##### TOTP

Para TOTP, os usuários devem verificar sua identidade usando um aplicativo autenticador (por exemplo, o aplicativo [Google Authenticator](https://support.google.com/accounts/answer/1066447?hl=pt-BR&ref_topic=2954345&sjid=13869154989116423594-EU)).

1\. Vá para as configurações de MFA no Zabbix em *Usuários* → *Autenticação* e habilite a autenticação multifator.

2\. Adicione um novo [método](#method-configuration) de MFA com a seguinte configuração:

-   Tipo: TOTP
-   Nome: Zabbix TOTP
-   Função de hash: SHA-1
-   Comprimento do código: 6

3\. Clique no botão *Adicionar* e depois no botão *Atualizar*.

4\. Vá para *Usuários* → [*Grupos de usuários*](/manual/web_interface/frontend_sections/users/user_groups) e crie um novo grupo de usuários com a seguinte [configuração](/manual/config/users_and_usergroups/usergroup#configuration):

-   Nome do grupo: TOTP group
-   Usuários: Admin
-   Autenticação multifator: Padrão (ou "Zabbix TOTP" se não estiver definido como padrão)

5\. Saia do Zabbix e faça login novamente usando suas credenciais.
Após o login bem-sucedido, você será solicitado a se inscrever na MFA, exibindo um código QR e uma chave secreta.

![](../../../../../../assets/en/manual/web_interface/frontend_sections/users/auth_mfa_totp_qr.png)

6\. Escaneie o código QR ou insira a chave secreta no aplicativo Google Authenticator.
O aplicativo irá gerar um código de verificação que você deve inserir para concluir o processo de login.

7\. Para logins subsequentes, recupere o código de verificação no aplicativo Google Authenticator e insira-o durante o login.

[comment]: # ({/75470f00-618ca622})

[comment]: # ({f4a7a665-dbf0ffa9})
##### Duo Universal Prompt

Para o Duo Universal Prompt, os usuários devem verificar sua identidade usando o aplicativo autenticador [Duo Mobile](https://duo.com/product/multi-factor-authentication-mfa/duo-mobile-app).

::: noteimportant
O método de MFA Duo Universal Prompt requer a instalação da extensão [php-curl](/manual/installation/requirements#frontend), acesso ao Zabbix via HTTPS e permissão para conexões de saída para os servidores Duo.
Além disso, se você [habilitou o Content Security Policy (CSP) no servidor web](/manual/best_practices/security/web_server#enabling-content-security-policy-csp-on-the-web-server), certifique-se de adicionar "duo.com" à diretiva CSP no arquivo de configuração do seu host virtual.
:::

1\. Cadastre-se para uma conta de administrador Duo gratuita em [Duo Signup](https://signup.duo.com).

2\. Abra o Painel de Administração Duo, vá para *Applications* → [*Protect an Application*](https://duo.com/docs/protecting-applications), pesquise o aplicativo *Web SDK* e clique em *Protect*.

3\. Anote as credenciais (Client ID, Client secret, API hostname) necessárias para configurar o método de MFA no Zabbix.

4\. Vá para as configurações de MFA no Zabbix em *Usuários* → *Autenticação* e habilite a autenticação multifator.

5\. Adicione um novo [método](#method-configuration) de MFA com a seguinte configuração:

-   Tipo: Duo Universal Prompt
-   Nome: Zabbix Duo
-   API hostname: (use o API hostname do Duo)
-   Client ID: (use o Client ID do Duo)
-   Client secret: (use o Client secret do Duo)

6\. Clique no botão *Adicionar* e depois no botão *Atualizar*.

7\. Vá para *Usuários* → [*Grupos de usuários*](/manual/web_interface/frontend_sections/users/user_groups) e crie um novo grupo de usuários com a seguinte [configuração](/manual/config/users_and_usergroups/usergroup#configuration):

-   Nome do grupo: Duo group
-   Usuários: Admin
-   Autenticação multifator: Padrão (ou "Zabbix Duo" se não estiver definido como padrão)

8\. Saia do Zabbix e faça login novamente usando suas credenciais.
Após o login bem-sucedido, você será solicitado a se inscrever no MFA e será redirecionado para o Duo.
Conclua a configuração do Duo e verifique seu usuário com o aplicativo Duo do seu telefone para fazer login.

9\. Para logins subsequentes, use o método de MFA apropriado fornecido pelo aplicativo Duo (como recuperar um código de verificação, responder a notificações push ou usar chaves físicas) e insira as informações necessárias durante o login.

[comment]: # ({/f4a7a665-dbf0ffa9})
