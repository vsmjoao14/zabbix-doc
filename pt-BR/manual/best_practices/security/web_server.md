[comment]: # ({f4bccb67-40cfdec2})
# 3 Servidor web

[comment]: # ({/f4bccb67-40cfdec2})

[comment]: # ({2ff4365d-129e34f5})
#### Visão geral

Esta seção contém as melhores práticas para configurar o servidor web de forma segura.

[comment]: # ({/2ff4365d-129e34f5})

[comment]: # ({a38dec5b-bb3706f4})
#### Forçando o redirecionamento da URL raiz para o Zabbix SSL

Em sistemas baseados em RHEL, adicione um host virtual à configuração do Apache (`/etc/httpd/conf/httpd.conf`) e defina um redirecionamento permanente da raiz do documento para a URL SSL do Zabbix.
Observe que `example.com` deve ser substituído pelo nome real do servidor.

```ini
# Adicione as linhas:

<VirtualHost *:*>
    ServerName example.com
    Redirect permanent / https://example.com
</VirtualHost>
```

Reinicie o serviço Apache para aplicar as alterações:

```bash
systemctl restart httpd.service
```

[comment]: # ({/a38dec5b-bb3706f4})

[comment]: # ({3d62d250-c7ee0bb2})
#### Habilitando HTTP Strict Transport Security (HSTS) no servidor web

Para proteger o frontend do Zabbix contra ataques de downgrade de protocolo, recomendamos habilitar a política [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) no servidor web.

Para habilitar a política HSTS para o seu frontend do Zabbix na configuração do Apache, siga estas etapas:

1\. Localize o arquivo de configuração do seu host virtual:

-   `/etc/httpd/conf/httpd.conf` em sistemas baseados em RHEL
-   `/etc/apache2/sites-available/000-default.conf` no Debian/Ubuntu

2\. Adicione a seguinte diretiva ao arquivo de configuração do seu host virtual:

```ini
<VirtualHost *:*>
    Header set Strict-Transport-Security "max-age=31536000"
</VirtualHost>
```

3\. Reinicie o serviço Apache para aplicar as alterações:

```bash
# Em sistemas baseados em RHEL:
systemctl restart httpd.service

# No Debian/Ubuntu
systemctl restart apache2.service
```

[comment]: # ({/3d62d250-c7ee0bb2})

[comment]: # ({09df8737-8057bf9f})
#### Aplicando cookies de sessão Secure e SameSite no Zabbix

Ao configurar o Zabbix, é essencial aplicar os atributos Secure e SameSite para cookies de sessão, a fim de aumentar a segurança e evitar ataques de falsificação de solicitação entre sites (CSRF). No entanto, aplicar ``SameSite=Strict`` pode causar problemas em determinados cenários, como:

-   Widgets de URL no dashboard exibindo "usuário não autenticado" ao incorporar iframes do mesmo domínio.
-   Usuários acessando o dashboard via HTTP em vez de HTTPS podem enfrentar problemas de login.
-   Impossibilidade de compartilhar URLs para seções específicas do menu do Zabbix ou hosts.

Para mitigar esses problemas, os usuários devem ter uma forma de ajustar a política SameSite.

1\. Cookies seguros

Definir o parâmetro ``secure`` garante que os cookies sejam transmitidos apenas por HTTPS, evitando a exposição em conexões não criptografadas.

Para habilitar cookies seguros no Zabbix, adicione ou modifique a seguinte configuração no servidor web:

Para Apache:

    Header always edit Set-Cookie ^(.*)$ $1;Secure

Para Nginx:

    proxy_cookie_path / "/; Secure";

Certifique-se de que o frontend do Zabbix seja acessado via HTTPS; caso contrário, cookies com o parâmetro ``Secure`` não serão enviados.

2\. Configurando o atributo SameSite

As configurações do servidor web também podem aplicar o atributo SameSite:

Para Apache:

    <IfModule mod_headers.c>
        Header onsuccess edit Set-Cookie (.*) "$1; SameSite=Strict"
    </IfModule>

Para Nginx (versão 1.19.3+):

    proxy_cookie_flags ~ samesite=Strict; # Substitua ~ por 'zbx_session' para especificidade

[comment]: # ({/09df8737-8057bf9f})

[comment]: # ({0291801e-55d3532e})
#### Habilitando a Content Security Policy (CSP) no servidor web

Para proteger o frontend do Zabbix contra ataques de Cross Site Scripting (XSS), injeção de dados e ataques semelhantes, recomendamos habilitar a Content Security Policy no servidor web.
Para isso, configure o servidor web para retornar o [cabeçalho HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy).

::: noteimportant
A configuração do cabeçalho CSP a seguir é apenas para a instalação padrão do frontend do Zabbix e para casos em que todo o conteúdo se origina do domínio do site (excluindo subdomínios).
Uma configuração diferente do cabeçalho CSP pode ser necessária se você estiver, por exemplo, configurando o widget [*URL*](/manual/web_interface/frontend_sections/dashboards/widgets/url) para exibir conteúdo dos subdomínios do site ou de domínios externos, trocando o *OpenStreetMap* por outro mecanismo de mapa ou adicionando CSS ou widgets externos.
Se você estiver usando o método de autenticação multifator Duo Universal Prompt [multi-factor authentication](/manual/web_interface/frontend_sections/users/authentication/mfa), certifique-se de adicionar "duo.com" à diretiva CSP no arquivo de configuração do seu virtual host.
:::

Para habilitar o CSP para o seu frontend do Zabbix na configuração do Apache, siga estas etapas:

1\. Localize o arquivo de configuração do seu virtual host:

-   `/etc/httpd/conf/httpd.conf` em sistemas baseados em RHEL
-   `/etc/apache2/sites-available/000-default.conf` no Debian/Ubuntu

2\. Adicione a seguinte diretiva ao arquivo de configuração do seu virtual host:

```ini
<VirtualHost *:*>
    Header set Content-Security-Policy: "default-src 'self' *.openstreetmap.org; script-src 'self' 'unsafe-inline' 'unsafe-eval'; connect-src 'self'; img-src 'self' data: *.openstreetmap.org; style-src 'self' 'unsafe-inline'; base-uri 'self'; form-action 'self';"
</VirtualHost>
```

3\. Reinicie o serviço Apache para aplicar as alterações:

```bash
# Em sistemas baseados em RHEL:
systemctl restart httpd.service

# No Debian/Ubuntu
systemctl restart apache2.service
```

[comment]: # ({/0291801e-55d3532e})

[comment]: # ({cc2b15aa-cd09dcd1})
#### Desabilitando a exposição de informações do servidor web

Para melhorar a segurança, é recomendável desabilitar todas as assinaturas do servidor web.

Por padrão, o servidor web está expondo a assinatura do software:

![](../../../../assets/en/manual/installation/requirements/software_signature.png)

A assinatura pode ser desabilitada adicionando os seguintes parâmetros ao arquivo de configuração do Apache:

```ini
ServerSignature Off
ServerTokens Prod
```

A assinatura do PHP (cabeçalho HTTP X-Powered-By) pode ser desabilitada alterando o arquivo de configuração `php.ini` (por padrão, a assinatura está desabilitada):

```ini
expose_php = Off
```

É necessário reiniciar o servidor web para que as alterações no arquivo de configuração sejam aplicadas.

Para segurança adicional, você pode usar a ferramenta *mod_security* com o Apache (pacote *libapache2-mod-security2*).
Esta ferramenta permite remover a assinatura do servidor em vez de remover apenas a versão da assinatura do servidor.
A assinatura do servidor pode ser alterada para qualquer valor definindo "SecServerSignature" para qualquer valor desejado após instalar o *mod_security*.

Consulte a documentação do seu servidor web para obter ajuda sobre como remover/alterar assinaturas de software.

[comment]: # ({/cc2b15aa-cd09dcd1})

[comment]: # ({2053690e-720052da})
#### Desabilitando as páginas de erro padrão do servidor web

Para evitar a exposição de informações, recomenda-se desabilitar as páginas de erro padrão.

Por padrão, um servidor web usa páginas de erro internas:

![](../../../../assets/en/manual/installation/requirements/error_page_text.png)

Essas páginas de erro padrão devem ser substituídas/removidas.
Por exemplo, a diretiva "ErrorDocument" pode ser usada para definir uma página/texto de erro personalizado para o servidor web Apache.

Consulte a documentação do seu servidor web para obter ajuda sobre como substituir/remover as páginas de erro padrão.

[comment]: # ({/2053690e-720052da})

[comment]: # ({5dd327a4-ba1547c0})
#### Removendo a página de teste do servidor web

Para evitar a exposição de informações, é recomendada a remoção da página de teste do servidor web.

Por padrão, o diretório webroot do servidor web Apache contém a página de teste `index.html`:

![](../../../../assets/en/manual/installation/requirements/test_page.png)

Consulte a documentação do seu servidor web para obter ajuda sobre como remover as páginas de teste padrão.

[comment]: # ({/5dd327a4-ba1547c0})

[comment]: # ({47163d34-7e4e4a45})
#### Definir o cabeçalho de resposta HTTP X-Frame-Options

Por padrão, o Zabbix é configurado com o parâmetro *Usar o cabeçalho HTTP X-Frame-Options* definido como `SAMEORIGIN`.
Isso significa que o conteúdo só pode ser carregado em um frame que tenha a mesma origem da própria página.

Os elementos do frontend do Zabbix que puxam conteúdo de URLs externas (nomeadamente, o [widget de dashboard de URL](/manual/web_interface/frontend_sections/dashboards/widgets/url)) exibem o conteúdo recuperado em uma sandbox com todas as restrições de sandboxing ativadas.

Essas configurações aumentam a segurança do frontend do Zabbix e fornecem proteção contra ataques de XSS e clickjacking.
Usuários *Super admin* podem [modificar](/manual/web_interface/frontend_sections/administration/general#security) os parâmetros *Usar sandboxing de iframe* e *Usar o cabeçalho HTTP X-Frame-Options* conforme necessário.
Por favor, avalie cuidadosamente os riscos e benefícios antes de alterar as configurações padrão.
Não é recomendado desativar completamente o sandboxing de iframe ou o cabeçalho HTTP X-Frame-Options.

[comment]: # ({/47163d34-7e4e4a45})

[comment]: # ({ac11e1b7-3f76ae70})
#### Ocultando o arquivo com a lista de senhas comuns

Para aumentar a complexidade dos ataques de força bruta de senha, recomenda-se limitar o acesso ao arquivo `ui/data/top_passwords.txt`.
Este arquivo contém uma lista das senhas mais comuns e específicas de contexto e impede que os usuários definam tais senhas (se o parâmetro *Evitar senhas fáceis de adivinhar* estiver ativado na [política de senha](/manual/web_interface/frontend_sections/users/authentication#internal_authentication)).

Para limitar o acesso ao arquivo `top_passwords.txt`, modifique a configuração do seu servidor web.

No Apache, o acesso ao arquivo pode ser limitado usando o arquivo `.htaccess`:

```ini
<Files "top_passwords.txt">
    Order Allow,Deny
    Deny from all
</Files>
```

No NGINX, o acesso ao arquivo pode ser limitado usando a diretiva `location`:

```ini
location = /data/top_passwords.txt {
    deny all;
    return 404;
}
```

[comment]: # ({/ac11e1b7-3f76ae70})
