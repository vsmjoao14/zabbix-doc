[comment]: # ({473c0010-d40475f4})
# 1 Email

[comment]: # ({/473c0010-d40475f4})

[comment]: # ({860d77dd-9d59e93d})
#### Visão geral

Para configurar o e-mail como canal de entrega de mensagens, é necessário configurar o e-mail como tipo de mídia e atribuir endereços específicos aos usuários.

::: noteclassic
Múltiplas notificações para um único evento serão agrupadas no mesmo tópico de e-mail.
:::

[comment]: # ({/860d77dd-9d59e93d})

[comment]: # ({7c46ce28-3711e99d})
#### Configuração

Para configurar e-mail como tipo de mídia:

1. Vá para *Alertas > Tipos de mídia*.
2. Clique em *Criar tipo de mídia* (ou clique em *E-mail* na lista de tipos de mídia predefinidos).

A aba **Tipo de mídia** contém atributos gerais do tipo de mídia:

![](../../../../../assets/en/manual/config/notifications/media/media_email.png){width="600"}

Todos os campos obrigatórios estão marcados com um asterisco vermelho.

:::notewarning
A senha é exportada em texto claro ao exportar a configuração do tipo de mídia de e-mail.
:::

Os seguintes parâmetros são específicos para o tipo de mídia de e-mail:

|Parâmetro|Descrição|
|--|--------|
|*Provedor de e-mail*|Selecione o provedor de e-mail: *SMTP genérico*, *Gmail*, *Gmail relay*, *Office365* ou *Office365 relay*.<br>Se você selecionar as opções relacionadas ao Gmail/Office365, será necessário apenas fornecer o endereço de e-mail do remetente e a senha; opções como *Servidor SMTP*, *Porta do servidor SMTP*, *SMTP helo* e *Segurança da conexão* serão preenchidas automaticamente pelo Zabbix. Veja também: [Tipos de mídia automatizados do Gmail/Office365](/manual/config/notifications/media#automated-gmailoffice365-media-types). |
|*Servidor SMTP*|Defina um servidor SMTP para lidar com mensagens de saída.<br>Este campo está disponível se *SMTP genérico* for selecionado como provedor de e-mail.|
|*Porta do servidor SMTP*|Defina a porta do servidor SMTP para lidar com mensagens de saída.<br>Este campo está disponível se *SMTP genérico* for selecionado como provedor de e-mail.|
|*E-mail*|O endereço inserido aqui será usado como o endereço **De** para as mensagens enviadas.<br>Adicionar um nome de exibição do remetente (como "Zabbix\_info" em *Zabbix\_info <zabbix\@company.com>* na captura de tela acima) com o endereço de e-mail real é suportado.<br>Existem algumas restrições para nomes de exibição em e-mails do Zabbix em comparação com o que é permitido pelo RFC 5322, conforme ilustrado pelos exemplos:<br>Exemplos válidos:<br>*zabbix\@company.com* (apenas endereço de e-mail, não é necessário usar colchetes angulares)<br>*Zabbix\_info <zabbix\@company.com>* (nome de exibição e endereço de e-mail entre colchetes angulares)<br>*∑Ω-monitoring <zabbix\@company.com>* (caracteres UTF-8 no nome de exibição)<br>Exemplos inválidos:<br>*Zabbix HQ zabbix\@company.com* (nome de exibição presente, mas sem colchetes angulares ao redor do endereço de e-mail)<br>*"Zabbix\\@\\<H(comment)Q\\>" <zabbix\@company.com>* (embora válido pelo RFC 5322, pares entre aspas e comentários não são suportados em e-mails do Zabbix)|
|*SMTP helo*|Defina um valor SMTP helo correto, normalmente um nome de domínio.<br>Se estiver vazio, o nome de domínio do e-mail será enviado (ou seja, o que vem após `@` no campo *E-mail*). Se não for possível obter o nome de domínio, um aviso de nível de depuração será registrado e o nome do host do servidor será enviado como domínio para o comando HELO.<br>Este campo está disponível se *SMTP genérico* for selecionado como provedor de e-mail.|
|*Segurança da conexão*|Selecione o nível de segurança da conexão:<br>**Nenhum** - não usar a opção [CURLOPT\_USE\_SSL](http://curl.haxx.se/libcurl/c/CURLOPT_USE_SSL.html)<br>**STARTTLS** - usar a opção CURLOPT\_USE\_SSL com valor CURLUSESSL\_ALL<br>**SSL/TLS** - o uso de CURLOPT\_USE\_SSL é opcional|
|*Verificar par SSL*|Marque a caixa de seleção para verificar o certificado SSL do servidor SMTP.<br>O valor da diretiva de configuração do servidor "SSLCALocation" deve ser colocado em [CURLOPT\_CAPATH](http://curl.haxx.se/libcurl/c/CURLOPT_CAPATH.html) para validação do certificado.<br>Isso define a opção cURL [CURLOPT\_SSL\_VERIFYPEER](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html).|
|*Verificar host SSL*|Marque a caixa de seleção para verificar se o campo *Common Name* ou o campo *Subject Alternate Name* do certificado do servidor SMTP corresponde.<br>Isso define a opção cURL [CURLOPT\_SSL\_VERIFYHOST](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html).|
|*Autenticação*|Selecione o nível de autenticação:<br>**Nenhum** - nenhuma opção cURL é definida<br>**Nome de usuário e senha** - implica "AUTH=\*" deixando a escolha do mecanismo de autenticação para o cURL|
|*Nome de usuário*|Nome de usuário a ser usado na autenticação.<br>Isso define o valor de [CURLOPT\_USERNAME](http://curl.haxx.se/libcurl/c/CURLOPT_USERNAME.html).<br>[Macros de usuário](/manual/appendix/macros/supported_by_location_user#other-locations) suportadas.|
|*Senha*|Senha a ser usada na autenticação.<br>Isso define o valor de [CURLOPT\_PASSWORD](http://curl.haxx.se/libcurl/c/CURLOPT_PASSWORD.html).<br>[Macros de usuário](/manual/appendix/macros/supported_by_location_user#other-locations) suportadas.<br>O valor inserido aqui é exportado como está ao exportar a configuração do tipo de mídia. Para evitar expor credenciais confidenciais em arquivos exportados, use uma macro de usuário (por exemplo, `{$EMAIL_SMTP_PASSWORD}`) em vez de uma senha literal — a referência da macro será exportada enquanto o valor secreto deve ser (re)configurado no sistema de destino.|
|*Formato da mensagem*|Selecione o formato da mensagem:<br>**HTML** - enviar como HTML<br>**Texto simples** - enviar como texto simples|

::: noteimportant
Para habilitar a autenticação SMTP, o servidor Zabbix deve ser compilado com a opção de [compilação](/manual/installation/install#configure_the_sources) `--with-libcurl`, que requer o libcurl (veja os requisitos do [servidor](/manual/installation/requirements#serverproxy) para detalhes da versão).
:::

Veja também [parâmetros comuns do tipo de mídia](/manual/config/notifications/media#common_parameters) para detalhes sobre como configurar mensagens padrão e opções de processamento de alertas.

[comment]: # ({/7c46ce28-3711e99d})

[comment]: # ({50e8f033-98f29ec0})
#### Testando

Para testar se um tipo de mídia de e-mail configurado funciona corretamente:

1. Localize o e-mail relevante na [lista](/manual/config/notifications/media#overview) de tipos de mídia.
2. Clique em *Testar* na última coluna da lista (uma janela de teste será aberta).
3. Digite um endereço de destinatário em *Enviar para*, o corpo da mensagem e, opcionalmente, o assunto.
4. Clique em *Testar* para enviar uma mensagem de teste.

Uma mensagem de sucesso ou falha no teste será exibida na mesma janela:

![](../../../../../assets/en/manual/config/notifications/media/test_email0.png){width="600"}

[comment]: # ({/50e8f033-98f29ec0})

[comment]: # ({2ab14131-5e74f274})
#### Mídia do usuário

Depois que o tipo de mídia de e-mail for configurado, vá para a seção *Usuários > Usuários* e edite o perfil do usuário para atribuir a mídia de e-mail ao usuário.
As etapas para configurar a mídia do usuário, comuns a todos os tipos de mídia, estão descritas na página [Tipos de mídia](/manual/config/notifications/media#user_media).

[comment]: # ({/2ab14131-5e74f274})
