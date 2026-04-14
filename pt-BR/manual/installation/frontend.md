[comment]: # ({cde02b58-9cceae9f})
# 6 Instalação da interface web

Esta seção fornece instruções passo a passo para instalar a interface web do Zabbix.
O frontend do Zabbix é escrito em PHP, portanto, para executá-lo, é necessário um servidor web com suporte a PHP.

[comment]: # ({/cde02b58-9cceae9f})

[comment]: # ({2fdfdee5-0c649c0e})
:::notetip
Você pode saber mais sobre como configurar SSL para o frontend do Zabbix consultando estas [melhores práticas](/manual/best_practices/security/cryptography#setting-up-ssl-for-zabbix-frontend).
:::

[comment]: # ({/2fdfdee5-0c649c0e})

[comment]: # ({52b4af5e-6b173526})
#### Tela de boas-vindas

Abra a URL do frontend do Zabbix no navegador.
Se você instalou o Zabbix a partir de pacotes, a URL é:

-   para Apache: *http://<server\_ip\_or\_name>/zabbix*
-   para Nginx: *http://<server\_ip\_or\_name>*

Você deve ver a primeira tela do assistente de instalação do frontend.

Use o menu suspenso *Idioma padrão* para alterar o idioma padrão do sistema e continuar o processo de instalação no idioma selecionado (opcional).
Para mais informações, consulte [Instalação de idiomas adicionais do frontend](/manual/appendix/install/locales).

Observe que definir o idioma como *English (en_US)* também ativará o formato de data/hora dos EUA no frontend.

![](../../../assets/en/manual/installation/install_1.png){width="600"}

[comment]: # ({/52b4af5e-6b173526})

[comment]: # ({5bb496b3-2458c643})
#### Verificação dos pré-requisitos

Certifique-se de que todos os pré-requisitos obrigatórios do frontend do Zabbix foram atendidos.

![](../../../assets/en/manual/installation/install_2.png){width="600"}

|Pré-requisito|Valor mínimo|Descrição|
|---|--|-----|
|*Versão do PHP*|8.0.0| |
|*Opção do PHP "memory\_limit"*|128MB|No php.ini: memory\_limit = 128M|
|*Opção do PHP "post\_max\_size"*|16MB|No php.ini: post\_max\_size = 16M|
|*Opção do PHP "upload\_max\_filesize"*|2MB|No php.ini: upload\_max\_filesize = 2M|
|*Opção do PHP "max\_execution\_time"*|300 segundos|No php.ini: max\_execution\_time = 300 (os valores 0 e -1 também são permitidos)|
|*Opção do PHP "max\_input\_time"*|300 segundos|No php.ini: max\_input\_time = 300 (os valores 0 e -1 também são permitidos)|
|*Suporte a bancos de dados PHP*|Um dos: MySQL, PostgreSQL, Oracle|Veja [Requisitos](/manual/installation/requirements#frontend) para a lista de todas as extensões PHP obrigatórias e opcionais. Observe que pré-requisitos opcionais não atendidos são exibidos com o status *Aviso* em vermelho, e o processo de configuração pode continuar mesmo que eles não sejam atendidos.|
|*PHP bcmath*|deve estar habilitado|^|
|*PHP mbstring*|deve estar habilitado|^|
|*Opção do PHP "mbstring.func\_overload"*|deve estar desabilitado|No php.ini: mbstring.func\_overload = 0|
|*Opção do PHP "session.auto\_start"*|deve estar desabilitado|No php.ini: session.auto\_start = 0|
|*Opção do PHP "arg\_separator.output"*|&|No php.ini: arg\_separator.output = "&" (o valor "&amp;amp;" também é permitido)|

::: noteimportant
Se o usuário ou grupo de usuários do Apache precisar ser alterado, verifique as permissões para a pasta de sessão; caso contrário, a configuração do Zabbix pode não conseguir continuar.
:::

[comment]: # ({/5bb496b3-2458c643})

[comment]: # ({3b20199f-879dc06f})
#### Configurar conexão com o banco de dados

Insira os detalhes para conectar ao banco de dados.
O banco de dados do Zabbix já deve estar criado.

Para MySQL, inserir `localhost` ou deixar o campo *Host do banco de dados* vazio resulta em conexão via o socket Unix padrão.
O formulário de configuração não fornece um campo separado para *Socket do banco de dados*, portanto, para usar um socket personalizado, configure-o nas configurações do Zabbix server (por exemplo, com [`DBSocket=`](/manual/appendix/config/zabbix_server#dbsocket) no zabbix_server.conf). Isso mantém o frontend alinhado com as configurações de conexão do server com o banco de dados.

Para PostgreSQL, se o campo *Host do banco de dados* for deixado vazio, o socket Unix padrão será usado.
Se um caminho de socket for inserido (por exemplo, `/var/run/pgbouncer`), esse socket Unix será usado em vez disso.

![](../../../assets/en/manual/installation/install_3a.png){width="600"}

Se a opção *Criptografia TLS do banco de dados* estiver marcada, campos adicionais para [configurar a conexão TLS](/manual/appendix/install/db_encrypt) com o banco de dados aparecerão no formulário (apenas MySQL ou PostgreSQL).

Se *Armazenar credenciais em* estiver definido como HashiCorp Vault ou CyberArk Vault, parâmetros adicionais ficarão disponíveis:

- para [HashiCorp Vault](/manual/config/secrets/hashicorp): endpoint da API do Vault, prefixo do vault, caminho do segredo e token de autenticação;

- para [CyberArk Vault](/manual/config/secrets/cyberark): endpoint da API do Vault, prefixo do vault, string de consulta do segredo e certificados.
Ao marcar a caixa *Certificados do Vault*, dois novos campos para especificar os caminhos para o arquivo de certificado SSL e o arquivo de chave SSL aparecerão.

![](../../../assets/en/manual/installation/install_3b.png){width="600"}

[comment]: # ({/3b20199f-879dc06f})

[comment]: # ({e717a950-98277238})
#### Configurações

A entrada de um nome para o Zabbix server é opcional, no entanto, se informado, ele será exibido na barra de menu e nos títulos das páginas.

Defina o [fuso horário](/manual/web_interface/time_zone#overview) padrão e o tema para o frontend.

![](../../../assets/en/manual/installation/install_4.png){width="600"}

[comment]: # ({/e717a950-98277238})

[comment]: # ({948c59fc-42398398})
#### Resumo da pré-instalação

Revise um resumo das configurações.

![](../../../assets/pt/manual/installation/install_5.png){width="600"}

[comment]: # ({/948c59fc-42398398})

[comment]: # ({2ec8b9b5-1124dd9e})
#### Instalar

Se estiver instalando o Zabbix a partir do código-fonte, baixe o arquivo de configuração e coloque-o em conf/ no subdiretório de documentos HTML do servidor web onde você copiou os arquivos PHP do Zabbix.

![](../../../assets/en/manual/installation/install_6.png){width="600"}

![](../../../assets/en/manual/installation/saving_zabbix_conf.png){width="350"}

::: notetip
Desde que o usuário do servidor web tenha acesso de gravação ao diretório conf/, o arquivo de configuração será salvo automaticamente e será possível prosseguir para a próxima etapa imediatamente.
:::

Conclua a instalação.

![](../../../assets/en/manual/installation/install_7.png){width="600"}

[comment]: # ({/2ec8b9b5-1124dd9e})

[comment]: # ({56f3e10b-d59dc4b9})
#### Login

O frontend do Zabbix está pronto! O nome de usuário padrão é **Admin**, a senha é **zabbix**.

![](../../../assets/en/manual/quickstart/login.png){width="350"}

Prossiga para [primeiros passos com o Zabbix](/manual/quickstart/login).

[comment]: # ({/56f3e10b-d59dc4b9})
