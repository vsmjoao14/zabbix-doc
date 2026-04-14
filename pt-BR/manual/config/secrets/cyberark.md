[comment]: # ({45508041-4ce68864})
# 1 Configuração do CyberArk

Esta seção explica como configurar o Zabbix para recuperar segredos do CyberArk Vault CV12.

O vault deve ser instalado e configurado conforme descrito na [documentação oficial do CyberArk](https://docs.cyberark.com/Product-Doc/OnlineHelp/PAS/12.1/en/Content/HomeTilesLPs/LP-Tile6.htm?tocpath=Installation%7C_____0).

Para saber mais sobre a configuração do TLS no Zabbix, consulte [*Armazenamento de segredos*](/manual/config/secrets#tls-configuration).

[comment]: # ({/45508041-4ce68864})

[comment]: # ({6d97a8fc-bf4f1f87})
### Credenciais do banco de dados

O acesso a um segredo com credenciais do banco de dados é configurado separadamente para cada componente do Zabbix.

#### Server e proxies

Para obter credenciais do banco de dados do vault para o Zabbix [server](/manual/appendix/config/zabbix_server) ou [proxy](/manual/appendix/config/zabbix_proxy), especifique os seguintes parâmetros de configuração no arquivo de configuração:

-   `Vault` - qual provedor de vault deve ser usado;
-   `VaultURL` - URL HTTP\[S\] do servidor de vault;
-   `VaultDBPath` - consulta ao segredo do vault contendo as credenciais do banco de dados que serão recuperadas pelas chaves "Content" e "UserName" (esta opção só pode ser usada se DBUser e DBPassword não estiverem especificados);
-   `VaultTLSCertFile`, `VaultTLSKeyFile` - nomes dos arquivos de certificado e chave SSL; configurar essas opções não é obrigatório, mas altamente recomendado;
-   `VaultPrefix` - prefixo personalizado para o caminho ou consulta do vault, dependendo do vault; se não especificado, o padrão mais adequado será usado.

:::noteimportant
O Zabbix server também usa os parâmetros de configuração `Vault`, `VaultURL`, `VaultTLSCertFile`, `VaultTLSKeyFile` e `VaultPrefix` para autenticação no vault ao processar macros de segredo do vault.
:::

O Zabbix server e o Zabbix proxy leem os parâmetros de configuração relacionados ao vault dos arquivos *zabbix_server.conf* e *zabbix_proxy.conf* na inicialização.

[comment]: # ({/6d97a8fc-bf4f1f87})

[comment]: # ({bc54d843-c8ed5f40})
##### Exemplo

1. No *zabbix_server.conf*, especifique os seguintes parâmetros:

```ini
Vault=CyberArk
VaultURL=https://127.0.0.1:1858
VaultDBPath=AppID=zabbix_server&Query=Safe=passwordSafe;Object=zabbix_server_database
VaultTLSCertFile=cert.pem
VaultTLSKeyFile=key.pem
VaultPrefix=/AIMWebService/api/Accounts?
```

2. O Zabbix enviará a seguinte solicitação de API para o cofre:

```bash
curl \
--header "Content-Type: application/json" \
--cert cert.pem \
--key key.pem \
https://127.0.0.1:1858/AIMWebService/api/Accounts?AppID=zabbix_server&Query=Safe=passwordSafe;Object=zabbix_server_database
```

3. A resposta do cofre conterá as chaves "Content" e "UserName":

```json
{
    "Content": <password>,
    "UserName": <username>,
    "Address": <address>,
    "Database": <Database>,
    "PasswordChangeInProcess":<PasswordChangeInProcess>
}
```

4. Como resultado, o Zabbix usará as seguintes credenciais para autenticação no banco de dados:

-   Nome de usuário: <username>
-   Senha: <password>

[comment]: # ({/bc54d843-c8ed5f40})

[comment]: # ({28af0777-f5f1a375})
#### Frontend

Para obter credenciais do banco de dados do vault para o frontend do Zabbix, especifique os seguintes parâmetros durante a [instalação](/manual/installation/frontend) do frontend.

1. Na etapa *Configurar conexão com o BD*, defina o parâmetro *Armazenar credenciais em* como "CyberArk Vault".

![](../../../../assets/pt/manual/config/cyberark_setup.png){width="600"}

2. Em seguida, preencha os parâmetros adicionais:

|Parâmetro|Obrigatório|Valor padrão|Descrição|
|---|-|---|------|
|Endpoint da API do Vault|sim|https://localhost:1858|Especifique a URL para conectar ao vault no formato `scheme://host:port`|
|Prefixo do Vault|não|/AIMWebService/api/Accounts?|Forneça um prefixo personalizado para o caminho ou consulta do vault. Se não for especificado, o padrão será usado.|
|String de consulta secreta do Vault|sim| |Uma consulta que especifica de onde as credenciais do banco de dados devem ser recuperadas.<br>Exemplo: `AppID=foo&Query=Safe=bar;Object=buzz`|
|Certificados do Vault|não| |Após marcar a caixa de seleção, parâmetros adicionais aparecerão permitindo configurar a autenticação do cliente. Embora este parâmetro seja opcional, é altamente recomendável habilitá-lo para comunicação com o CyberArk Vault.|
|Arquivo de certificado SSL|não|conf/certs/cyberark-cert.pem|Caminho para o arquivo de certificado SSL. O arquivo deve estar no formato PEM.<br>Se o arquivo de certificado também contiver a chave privada, deixe o parâmetro de arquivo de chave SSL vazio.|
|Arquivo de chave SSL|não|conf/certs/cyberark-key.pem|Nome do arquivo de chave privada SSL usado para autenticação do cliente. O arquivo deve estar no formato PEM.|

[comment]: # ({/28af0777-f5f1a375})

[comment]: # ({b61b85b6-11bde60a})
### Valores de macro de usuário

Para usar o CyberArk Vault para armazenar valores de macro de usuário *Vault secret*, certifique-se de que:

-   O Zabbix server está [configurado](/manual/config/secrets/cyberark#server_and_proxies) para trabalhar com o CyberArk Vault;
-   O parâmetro *Vault provider* em [*Administração → Geral → Outros*](/manual/web_interface/frontend_sections/administration/general#other) está definido como "CyberArk Vault".

![](../../../../assets/en/manual/config/provider_cyberark.png)

:::noteclassic
Apenas o Zabbix server requer acesso aos valores de macro *Vault secret* do vault.
Outros componentes do Zabbix (proxy, frontend) não precisam desse acesso.
:::

O valor da macro deve conter uma consulta (como `query:key`).

Veja [*Macros de segredo do Vault*](/manual/config/macros/secret_macros#vault_secret) para informações detalhadas sobre o processamento do valor da macro pelo Zabbix.

[comment]: # ({/b61b85b6-11bde60a})

[comment]: # ({d8f91274-1b41be0a})
#### Sintaxe da consulta

O símbolo de dois pontos (":") é reservado para separar a consulta da chave.

Se uma consulta contiver uma barra ou dois pontos, esses símbolos devem ser codificados em URL ("/" é codificado como "%2F", ":" é codificado como "%3A").

[comment]: # ({/d8f91274-1b41be0a})

[comment]: # ({6ca402c3-423b1929})
#### Exemplo

1. No Zabbix, adicione uma macro de usuário {$PASSWORD} do tipo *Vault secret* e com o valor `AppID=zabbix_server&Query=Safe=passwordSafe;Object=zabbix:Content`

![](../../../../assets/en/manual/config/cyberark_macro.png)

2. O Zabbix enviará a seguinte solicitação de API para o vault:

```bash
curl \
--header "Content-Type: application/json" \
--cert cert.pem \
--key key.pem \
https://127.0.0.1:1858/AIMWebService/api/Accounts?AppID=zabbix_server&Query=Safe=passwordSafe;Object=zabbix_server_database
```

3. A resposta do vault conterá a chave "Content":

```json
{
    "Content": <password>,
    "UserName": <username>,
    "Address": <address>,
    "Database" :<Database>,
    "PasswordChangeInProcess":<PasswordChangeInProcess>
}
```

4. Como resultado, o Zabbix resolverá a macro {$PASSWORD} para o valor - <password>

[comment]: # ({/6ca402c3-423b1929})

[comment]: # ({4f5314a4-f5e60a12})
### Atualizar a configuração existente

Para atualizar uma configuração existente para recuperar segredos de um CyberArk Vault:

1. Atualize os parâmetros do arquivo de configuração do Zabbix server ou proxy conforme descrito na seção [*Credenciais do banco de dados*](#database-credentials).

2. Atualize as configurações de conexão com o banco de dados reconfigurando o frontend do Zabbix e especificando os parâmetros necessários conforme descrito na seção [*Frontend*](#frontend).
Para reconfigurar o frontend do Zabbix, abra a URL de configuração do frontend no navegador:

-   para Apache: http://<server_ip_ou_nome>/zabbix/setup.php
-   para Nginx: http://<server_ip_ou_nome>/setup.php

Como alternativa, esses parâmetros podem ser definidos no [arquivo de configuração do frontend](/manual/installation/frontend#install) (*zabbix.conf.php*):

```ini
$DB['VAULT']                    = 'CyberArk';
$DB['VAULT_URL']                = 'https://127.0.0.1:1858';
$DB['VAULT_DB_PATH']            = 'AppID=foo&Query=Safe=bar;Object=buzz';
$DB['VAULT_TOKEN']              = '';
$DB['VAULT_CERT_FILE']          = 'conf/certs/cyberark-cert.pem';
$DB['VAULT_KEY_FILE']           = 'conf/certs/cyberark-key.pem';
$DB['VAULT_PREFIX']             = '';
```

3. Configure macros de usuário conforme descrito na seção [*Valores de macro de usuário*](#user-macro-values), se necessário.

Para atualizar uma configuração existente para recuperar segredos de um HashiCorp Vault, consulte [*Configuração do HashiCorp*](/manual/config/secrets/hashicorp#update-existing-configuration).

[comment]: # ({/4f5314a4-f5e60a12})




