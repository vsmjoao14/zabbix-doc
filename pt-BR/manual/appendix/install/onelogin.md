[comment]: # ({c305c620-23bd62a5})
# 13 Configuração do SAML com OneLogin

[comment]: # ({/c305c620-23bd62a5})

[comment]: # ({b873fa12-2fcac093})
#### Visão geral

Esta seção fornece diretrizes para configurar o login único e o provisionamento de usuários no Zabbix a partir do [OneLogin](https://onelogin.com) usando autenticação SAML 2.0.

[comment]: # ({/b873fa12-2fcac093})

[comment]: # ({b1fbe677-04a34e60})
#### Configuração do OneLogin

[comment]: # ({/b1fbe677-04a34e60})

[comment]: # ({ac4e104b-f0ff96b7})
##### Criando o aplicativo

1\. Faça login na sua conta no OneLogin. Para fins de teste, você pode criar uma conta de desenvolvedor gratuita no OneLogin.

2\. Na interface web do OneLogin, navegue até *Applications → Applications*.

3\. Clique em "Add App" e procure pelo aplicativo apropriado. As diretrizes nesta página são baseadas no exemplo do aplicativo *SCIM Provisioner with SAML (SCIM v2 Enterprise, full SAML)*.

4\. Para começar, você pode querer personalizar o nome de exibição do seu aplicativo. Você também pode adicionar o ícone e os detalhes do aplicativo. Depois disso, clique em *Save*.

[comment]: # ({/ac4e104b-f0ff96b7})

[comment]: # ({3bcbc5e8-58a8c759})
##### Configurando o provisionamento SSO/SCIM

1\. Em *Configuration* -> *Application details*, defina o endpoint de single sign-on do Zabbix `http://<zabbix-instance-url>/zabbix/index_sso.php?acs` como valor dos seguintes campos:

-   *ACS (Consumer) URL Validator*
-   *ACS (Consumer) URL*

Observe o uso de "http", e não "https", para que o parâmetro `acs` não seja cortado na requisição.

![](../../../../assets/en/manual/appendix/install/onelogin_endpoints.png){width="600"}

Também é possível usar "https". Para que isso funcione com o Zabbix, é necessário adicionar ao arquivo `conf/zabbix.conf.php` a seguinte linha:

```
$SSO['SETTINGS'] = ['use_proxy_headers' => true];
```

Deixe as outras opções com seus valores padrão.

2\. Em *Configuration* -> *API connection*, defina os seguintes valores:

-   *SCIM Base URL*: `https://<zabbix-instance-url>/zabbix/api_scim.php`
-   *SCIM JSON Template*: deve conter todos os atributos personalizados que você deseja passar para o Zabbix via SCIM, como `user_name`, `user_lastname`, `user_email` e `user_mobile`:

```
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:User"
  ],
  "userName": "{$parameters.scimusername}",
  "name": {
    "familyName": "{$user.lastname}",
    "givenName": "{$user.firstname}"
  },
   "user_name": "{$user.firstname}",
   "user_lastname": "{$user.lastname}",
   "user_mobile": "{$user.phone}",
   "user_email": "{$user.email}"
}
```
Os nomes dos atributos são arbitrários. Podem ser usados nomes de atributos diferentes, porém, é necessário que correspondam ao respectivo valor do campo nas configurações SAML do Zabbix.

Observe que, para que o provisionamento de usuários funcione, o OneLogin precisa receber em resposta um atributo 'name' com 'givenName' e 'familyName', mesmo que não seja exigido pelo provedor de serviço. Portanto, é necessário especificar isso no schema na parte de configuração do aplicativo.

-   *SCIM Bearer Token*: insira um token de API do Zabbix com permissões de Super admin.

Clique em *Enable* para ativar a conexão.

![](../../../../assets/en/manual/appendix/install/onelogin_api_connection.png){width="600"}

3\. Na página *Provisioning*, habilite a opção Provisioning:

![](../../../../assets/en/manual/appendix/install/onelogin_provisioning.png){width="600"}

4\. A página *Parameters* contém uma lista de parâmetros padrão:

-   Certifique-se de que o 'scimusername' corresponda ao valor de login do usuário no OneLogin (por exemplo, e-mail);
-   Marque a opção *Include in User Provisioning* para o parâmetro 'Groups';
-   Clique em "+" para criar os parâmetros personalizados necessários para as asserções SAML e o provisionamento de usuários, como `user_name`, `user_lastname`, `user_email` e `user_mobile`:

![](../../../../assets/en/manual/appendix/install/onelogin_param_add.png)

Ao adicionar um parâmetro, certifique-se de marcar as opções *Include in SAML assertion* e *Include in User Provisioning*.

-   Adicione um parâmetro 'group' que corresponda aos papéis de usuário no OneLogin. Os papéis de usuário serão passados como uma string, separados por ponto e vírgula `;`. Os papéis de usuário do OneLogin serão usados para criar grupos de usuários no Zabbix:

![](../../../../assets/en/manual/appendix/install/onelogin_param_group.png)

Verifique a lista de parâmetros:

![](../../../../assets/en/manual/appendix/install/onelogin_params.png){width="600"}

5\. Na página *Rules*, crie mapeamentos de papéis de usuário para o parâmetro padrão Groups.

![](../../../../assets/en/manual/appendix/install/onelogin_rule_edit.png){width="600"}

Você pode usar uma expressão regular para passar papéis específicos como grupos. Os nomes dos papéis não devem conter `;`, pois o OneLogin o utiliza como separador ao enviar um atributo com vários papéis.

[comment]: # ({/3bcbc5e8-58a8c759})

[comment]: # ({ba0bd783-9be86dbb})
#### Configuração do Zabbix

1\. No Zabbix, acesse as [configurações SAML](/manual/web_interface/frontend_sections/users/authentication/saml#setting-up-zabbix) 
e preencha as opções de configuração com base na configuração do OneLogin:

![](../../../../assets/en/manual/appendix/install/onelogin_zabbix_conf.png){width="600"}

|Campo do Zabbix|Campo de configuração no OneLogin|Valor de exemplo|
|----|----|--|
|*IdP entity ID*|Issuer URL<br>(veja a aba SSO do seu aplicativo no OneLogin)| |
|*SSO service URL*|SAML 2.0 Endpoint (HTTP)<br>(veja a aba SSO do seu aplicativo no OneLogin)| |
|*SLO service URL*|SLO Endpoint (HTTP)<br>(veja a aba SSO do seu aplicativo no OneLogin)| |
|*Username attribute*|Parâmetro personalizado|`user_email`|
|*Group name attribute*|Parâmetro personalizado|`group`|
|*User name attribute*|Parâmetro personalizado|`user_name`|
|*User last name attribute*|Parâmetro personalizado|`user_lastname`|

Também é necessário configurar o mapeamento de grupos de usuários. O mapeamento de mídia é opcional. Clique em *Atualizar* para salvar essas configurações.

2\. Baixe o certificado fornecido pelo OneLogin e coloque-o em `conf/certs` da instalação do frontend do Zabbix, como idp.crt.

Defina as permissões 644 executando:

    chmod 644 idp.crt

Você pode acessar o download do certificado no OneLogin em *Applications* -> *SSO* -> clique em *View details* abaixo do certificado atual.

É possível usar um nome e local de certificado diferente. Nesse caso, certifique-se de adicionar ao `conf/zabbix.conf.php` a seguinte linha:

```
$SSO['IDP_CERT'] = 'path/to/certname.crt';
```

[comment]: # ({/ba0bd783-9be86dbb})

[comment]: # ({91a2d08a-09c52023})
#### Provisionamento de usuários SCIM

Com o provisionamento de usuários ativado, agora é possível adicionar/atualizar usuários e seus papéis no OneLogin e tê-los imediatamente provisionados no Zabbix.

Por exemplo, você pode criar um novo usuário:

![](../../../../assets/en/manual/appendix/install/onelogin_user.png){width="600"}

Adicione-o a um papel de usuário e ao aplicativo que irá provisionar o usuário:

![](../../../../assets/en/manual/appendix/install/onelogin_add_to_role.png){width="600"}

Ao salvar o usuário, ele será provisionado no Zabbix. Em Aplicativo -> Usuários, você pode verificar o status de provisionamento dos usuários atuais do aplicativo:

![](../../../../assets/en/manual/appendix/install/onelogin_provisioned.png){width="600"}

Se for provisionado com sucesso, o usuário poderá ser visto na lista de usuários do Zabbix.

![](../../../../assets/en/manual/appendix/install/onelogin_users_zbx.png){width="600"}

[comment]: # ({/91a2d08a-09c52023})
