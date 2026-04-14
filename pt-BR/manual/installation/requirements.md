[comment]: # ({02b10f8d-02b10f8d})
# 2 Requisitos

[comment]: # ({/02b10f8d-02b10f8d})

[comment]: # ({80330f65-80330f65})
#### Hardware

[comment]: # ({/80330f65-80330f65})

[comment]: # ({b619c2b7-4ae00568})
**Memória**

O Zabbix requer memória física e em disco.
A quantidade de memória em disco necessária obviamente depende do número de hosts e parâmetros que estão sendo monitorados.
Se você planeja manter um histórico longo dos parâmetros monitorados, deve considerar pelo menos alguns gigabytes para ter espaço suficiente para armazenar o histórico no banco de dados.
Cada processo do daemon do Zabbix requer várias conexões com um servidor de banco de dados.
A quantidade de memória alocada para a conexão depende da configuração do mecanismo de banco de dados.

::: noteclassic
Quanto mais memória física você tiver, mais rápido o banco de dados (e, portanto, o Zabbix) funcionará.
:::

[comment]: # ({/b619c2b7-4ae00568})

[comment]: # ({69817f9c-7967309a})
**CPU**

O Zabbix e especialmente o banco de dados do Zabbix podem exigir recursos significativos de CPU, dependendo do número de parâmetros monitorados e do mecanismo de banco de dados escolhido.

[comment]: # ({/69817f9c-7967309a})

[comment]: # ({cdbb8a16-1cbee7bf})
**Outro hardware**

Uma porta de comunicação serial e um modem GSM serial são necessários para usar o suporte a notificações SMS no Zabbix.
Conversores USB-para-serial também funcionarão.

[comment]: # ({/cdbb8a16-1cbee7bf})

[comment]: # ({16a741e9-42d1d93e})
#### Exemplos de configuração de hardware

A tabela fornece exemplos de configuração de hardware, assumindo uma plataforma **Linux/BSD/Unix**.

Estes são exemplos de tamanho e configuração de hardware para começar.
Cada instalação do Zabbix é única.
Certifique-se de avaliar o desempenho do seu sistema Zabbix em um ambiente de homologação ou desenvolvimento, para que você possa entender totalmente seus requisitos antes de implantar a instalação do Zabbix em seu ambiente de produção.

|Tamanho da instalação|Métricas monitoradas^**1**^|Núcleos de CPU/vCPU|Memória<br>(GiB)|Banco de dados|Amazon EC2^**2**^|
|-|-|-|-|--|--|
|Pequena|1 000|2|8|MySQL Server,<br>Percona Server,<br>MariaDB Server,<br>PostgreSQL|m6i.large/m6g.large|
|Média|10 000|4|16|MySQL Server,<br>Percona Server,<br>MariaDB Server,<br>PostgreSQL|m6i.xlarge/m6g.xlarge|
|Grande|100 000|16|64|MySQL Server,<br>Percona Server,<br>MariaDB Server,<br>PostgreSQL,<br>Oracle|m6i.4xlarge/m6g.4xlarge|
|Muito grande|1 000 000|32|96|MySQL Server,<br>Percona Server,<br>MariaDB Server,<br>PostgreSQL,<br>Oracle|m6i.8xlarge/m6g.8xlarge|

^**1**^ 1 métrica = 1 item + 1 trigger + 1 gráfico<br>
^**2**^ Exemplo com instâncias EC2 de uso geral da Amazon, usando arquitetura ARM64 ou x86_64, um tipo de instância apropriado como Compute/Memory/Storage otimizado deve ser selecionado durante a avaliação e teste da instalação do Zabbix antes de instalar em seu ambiente de produção.

::: noteclassic
A configuração real depende muito do número de items ativos e das taxas de atualização (veja a seção [tamanho do banco de dados](#database-size) desta página para mais detalhes).
É altamente recomendável executar o banco de dados em um servidor separado para instalações grandes.
:::

[comment]: # ({/16a741e9-42d1d93e})

[comment]: # ({db40fc11-ad0c32cf})
#### Plataformas suportadas

Devido aos requisitos de segurança e à natureza crítica do servidor de monitoramento, o UNIX é o único sistema operacional que pode fornecer consistentemente o desempenho, a tolerância a falhas e a resiliência necessários.
O Zabbix opera nas versões líderes de mercado.

Os componentes do Zabbix estão disponíveis e foram testados nas seguintes plataformas:

|Plataforma|Server|Agent|Agent 2|Comentários|
|-|-|-|-|------|
|Linux|x|x|x| |
|Windows|\-|x|x|O agent do Zabbix é suportado em todas as versões desktop e server desde o Windows XP (64 bits)/Server 2003.<br><br>O agent 2 do Zabbix é suportado em todas as versões desktop e server desde o Windows 10 (32 bits)/Server 2016, pois é compilado apenas com uma [versão Go suportada](/manual/installation/requirements#agent-2) para evitar vulnerabilidades críticas de segurança. Desde o Go 1.21, as [versões mínimas exigidas do Windows](https://go.dev/wiki/MinimumRequirements#windowswindows) foram elevadas, tornando o Windows 10/Server 2016 a versão mínima para o agent 2 do Zabbix.|
|macOS|x|x|\-| |
|IBM AIX|x|x|\-|O agent do Zabbix não funciona em plataformas AIX abaixo das versões 6.1 TL07 / 7.1 TL01.|
|FreeBSD|x|x|\-| |
|OpenBSD|x|x|\-| |
|Solaris|x|x|\-| |
|NetBSD|x|x|\-| |
|HP-UX|x|x|\-| |

::: noteclassic
O server/agent do Zabbix pode funcionar em outros sistemas operacionais semelhantes ao Unix.
:::

::: noteimportant
O Zabbix desabilita core dumps se compilado com criptografia e não inicia se o sistema não permitir a desativação de core dumps.
:::

[comment]: # ({/db40fc11-ad0c32cf})

[comment]: # ({5f905dac-323b6241})
#### Software necessário

O Zabbix é construído em torno de servidores web modernos, principais mecanismos de banco de dados e linguagem de script PHP.

[comment]: # ({/5f905dac-323b6241})

[comment]: # ({fbc6bc38-fd454df8})
##### Software externo de terceiros

Se declarado como obrigatório, o software/biblioteca é estritamente necessário.
Os opcionais são necessários para suportar alguma função específica.

|Software|Status obrigatório|Versões suportadas|Comentários|
|--|-|-|------|
|*MySQL/Percona*|Um dos|8.0.30-9.6.X|Necessário se o MySQL (ou Percona) for usado como banco de dados backend do Zabbix. O mecanismo InnoDB é obrigatório.<br><br>Adicionado suporte para versões do MySQL:<br>- 8.4.X desde o Zabbix 7.0.1;<br>- 9.0.X desde o Zabbix 7.0.2;<br>- 9.5.X desde o Zabbix 7.0.22;<br>- 9.6.X desde o Zabbix 7.0.25.<br><br>Recomendamos o uso da biblioteca [C API (libmysqlclient)](https://dev.mysql.com/downloads/c-api/) para compilar o server/proxy.|
|*MariaDB*|^|10.5.00-12.2.X|O mecanismo InnoDB é obrigatório.<br><br>A versão recomendada é a 11.4.<br><br>Recomendamos o uso da biblioteca [MariaDB Connector/C](https://downloads.mariadb.org/connector-c/) para compilar o server/proxy.<br><br>Adicionado suporte para versões do MariaDB:<br>- 11.4.X desde o Zabbix 7.0.1;<br>- 11.5.X desde o Zabbix 7.0.4;<br>- 12.0.X desde o Zabbix 7.0.19;<br>- 12.2.X desde o Zabbix 7.0.25.<br><br>Veja também: [Possíveis deadlocks com MariaDB](/manual/installation/known_issues#possible-deadlocks-with-mysqlmariadb) e [Acesso a elementos da interface com MariaDB 10.5.1-10.5.9](/manual/installation/known_issues#access-to-ui-elements-with-mariadb-10.5.110.5.9).|
|*Oracle*|^|19c - 21c|Necessário se o Oracle for usado como banco de dados backend do Zabbix.<br>O suporte ao Oracle DB está **obsoleto** desde o Zabbix 7.0.|
|*PostgreSQL*|^|13.0-18.X|Necessário se o PostgreSQL for usado como banco de dados backend do Zabbix.<br>Dependendo do tamanho da instalação, pode ser necessário aumentar a propriedade de configuração *work_mem* do PostgreSQL (4MB é o valor padrão), para que a quantidade de memória usada pelo banco de dados para uma determinada operação seja suficiente e a execução da consulta não demore muito.<br><br>Adicionado suporte para versões do PostgreSQL:<br>- 17.X desde o Zabbix 7.0.6;<br>- 18.X desde o Zabbix 7.0.20.|
|*TimescaleDB* para PostgreSQL|^|2.13.0-2.26.X|Necessário se o TimescaleDB for usado como extensão do banco de dados PostgreSQL. Certifique-se de instalar o TimescaleDB Community Edition, que suporta compressão.<br><br>Observe que o PostgreSQL 15 é suportado desde o TimescaleDB 2.10.<br>Você também pode consultar a [documentação do TimescaleDB](https://docs.tigerdata.com/self-hosted/latest/upgrades/upgrade-pg/) para detalhes sobre a compatibilidade de versões entre PostgreSQL e TimescaleDB.<br><br>Adicionado suporte para versões do TimescaleDB:<br>- 2.15.X desde o Zabbix 7.0.1;<br>- 2.16.X desde o Zabbix 7.0.4;<br>- 2.17.X desde o Zabbix 7.0.6;<br>- 2.18.X desde o Zabbix 7.0.10;<br>- 2.19.X desde o Zabbix 7.0.13;<br>- 2.20.X desde o Zabbix 7.0.17;<br>- 2.21.X desde o Zabbix 7.0.18;<br>- 2.22.X desde o Zabbix 7.0.20;<br>- 2.23.X desde o Zabbix 7.0.22;<br>- 2.24.X desde o Zabbix 7.0.23;<br>- 2.25.X desde o Zabbix 7.0.24;<br>- 2.26.X desde o Zabbix 7.0.25.|
|*SQLite*|Opcional|3.3.5-3.34.X|O SQLite é suportado apenas com proxies Zabbix. Necessário se o SQLite for usado como banco de dados do proxy Zabbix.|
|*Elasticsearch*|^|7.X|O Elasticsearch é suportado apenas com servers Zabbix, exclusivamente para armazenar dados de histórico. O suporte ao Elasticsearch é atualmente experimental. Veja também o software necessário para [server/proxy](#serverproxy).|
|*smartmontools*|^|7.1 ou superior|Necessário para o Zabbix agent 2.|
|*who*|^| |Necessário para o plugin user count.|
|*dpkg*|^| |Necessário para o plugin system.sw.packages.|
|*pkgtool*|^| |Necessário para o plugin system.sw.packages.|
|*rpm*|^| |Necessário para o plugin system.sw.packages.|
|*pacman*|^| |Necessário para o plugin system.sw.packages.|
|*q applets*|^| |`qlist` e `qsize`, como parte do [q applets](https://wiki.gentoo.org/wiki/Q_applets), são necessários para o plugin system.sw.packages no Gentoo Linux.|

::: noteclassic
Embora o Zabbix possa funcionar com bancos de dados disponíveis nos sistemas operacionais, para a melhor experiência, recomendamos o uso de bancos de dados instalados a partir dos repositórios oficiais dos desenvolvedores dos bancos de dados.
:::

[comment]: # ({/fbc6bc38-fd454df8})

[comment]: # ({34dc4972-75f0586e})
##### Frontend

A largura mínima de tela suportada para o frontend do Zabbix é de 1200px.

Se declarado como obrigatório, o software/biblioteca é estritamente necessário.
Os opcionais são necessários para suportar alguma função específica.

|Software|Status obrigatório|Versões suportadas|Comentários|
|--|-|-|------|
|*PHP*|Sim|8.0.0 - 8.5.X|Adicionado suporte para versões do PHP:<br>- 8.4.X desde o Zabbix 7.0.10;<br>- 8.5.X desde o Zabbix 7.0.25.|
|*Apache*|Um dos|2.4 ou superior| |
|*Nginx*|^|1.20 ou superior| |
|*MySQL*|Um dos|Veja [Software externo de terceiros](/manual/installation/requirements#third-party-external-surrounding-software)| |
|*PostgreSQL*|^|^| |
|*Oracle*|^|^| |
|***Extensões PHP***|<|<|<|
|*mysqli*|Sim| |Necessário se o MySQL for usado como banco de dados backend do Zabbix.|
|*pgsql*|^| |Necessário se o PostgreSQL for usado como banco de dados backend do Zabbix.|
|*oci8*|^| |Necessário se o Oracle for usado como banco de dados backend do Zabbix.|
|*bcmath*|^| |php-bcmath (*--enable-bcmath*)|
|*mbstring*|^| |php-mbstring (*--enable-mbstring*)|
|*sockets*|^| |php-net-socket (*--enable-sockets*); necessário para suporte a scripts de usuário.|
|*gd*|^|2.0.28 ou superior|php-gd (se fornecido como pacote separado pelo distribuidor); a extensão PHP GD deve suportar imagens PNG (*--with-png-dir*), imagens JPEG (*--with-jpeg-dir*) e FreeType 2 (*--with-freetype-dir*). A versão 2.3.0 ou superior pode ser necessária para evitar possíveis [sobreposições de texto em gráficos](/manual/installation/known_issues#text-overlapping) para alguns idiomas do frontend.|
|*libxml*|^|2.6.15 ou superior|php-xml (se fornecido como pacote separado pelo distribuidor)|
|*xmlwriter*|^| |php-xmlwriter (se fornecido como pacote separado pelo distribuidor)|
|*xmlreader*|^| |php-xmlreader (se fornecido como pacote separado pelo distribuidor)|
|*ctype*|^| |php-ctype (*--enable-ctype*)|
|*session*|^| |php-session (se fornecido como pacote separado pelo distribuidor)|
|*ldap*|Não| |php-ldap; necessário para autenticação LDAP.|
|*openssl*|^| |php-openssl; necessário para autenticação SAML.|
|*gettext*|^| |php-gettext (*--with-gettext*); necessário para traduções.|
|*cURL*|^| |php-curl; necessário para Duo Universal Prompt [MFA](/manual/web_interface/frontend_sections/users/authentication/mfa).|

Bibliotecas de frontend de terceiros fornecidas com o Zabbix:

|Biblioteca|Status obrigatório|Versão fornecida|Comentários|
|--|-|-|------|
|[jQuery JavaScript Library](https://jquery.com/)|Sim|3.6.0|Biblioteca JavaScript que simplifica o processo de desenvolvimento entre navegadores.|
|[jQuery UI](https://jqueryui.com/)|^|1.12.1|Um conjunto de interações de interface do usuário, efeitos, widgets e temas construídos sobre o jQuery.|
|[SAML PHP Toolkit](https://github.com/onelogin/php-saml)|^|4.3.1|Um toolkit PHP que adiciona suporte à autenticação SAML 2.0 para poder fazer login no Zabbix.<br><br>Histórico de versões fornecidas:<br>- 4.0.0 desde o Zabbix 7.0.0;<br>- 4.3.1 desde o Zabbix 7.0.24 (recomendado).|
|[Symfony Yaml Component](https://symfony.com/doc/current/components/yaml.html)|^|5.1.0|Adiciona suporte para exportar e importar elementos de configuração do Zabbix no formato YAML.|

::: noteclassic
O Zabbix também pode funcionar em versões anteriores do Apache, MySQL, Oracle e PostgreSQL.
:::

::: noteimportant
Para outras fontes além da padrão DejaVu, a função PHP [imagerotate](http://php.net/manual/en/function.imagerotate.php) pode ser necessária.
Se estiver ausente, essas fontes podem ser renderizadas incorretamente quando um gráfico for exibido.
Esta função só está disponível se o PHP for compilado com GD incorporado, o que não é o caso no Debian e em outras distribuições.
:::

Bibliotecas de terceiros usadas para escrever e depurar o código do frontend do Zabbix:

|Biblioteca|Status obrigatório|Versão mínima|Descrição|
|--|-|-|------|
|[Composer](https://getcomposer.org/)|Não|2.4.1|Um gerenciador de pacotes em nível de aplicativo para PHP que fornece um formato padrão para gerenciar dependências de software PHP e bibliotecas necessárias.|
|[PHPUnit](https://phpunit.de/)|^|8.5.29|Um framework de teste unitário PHP para testar o frontend do Zabbix.|
|[SASS](https://sass-lang.com/)|^|3.4.22|Uma linguagem de script de pré-processador que é interpretada e compilada em Cascading Style Sheets (CSS).|

[comment]: # ({/34dc4972-75f0586e})

[comment]: # ({8e3571e9-dda86afe})
##### Navegador web no lado do cliente

Cookies e JavaScript devem estar habilitados.

As versões estáveis mais recentes do Google Chrome, Mozilla Firefox, Microsoft Edge, Apple Safari e Opera são suportadas.

::: notewarning
A política de mesma origem para IFrames está implementada, o que significa que o Zabbix não pode ser colocado em frames em um domínio diferente.<br><br>
Ainda assim, páginas colocadas em um frame do Zabbix terão acesso ao frontend do Zabbix (através de JavaScript) se a página que é colocada no frame e o frontend do Zabbix estiverem no mesmo domínio.
Uma página como `http://secure-zabbix.com/cms/page.html`, se colocada em painéis em `http://secure-zabbix.com/zabbix/`, terá acesso total ao Zabbix via JS.
:::

[comment]: # ({/8e3571e9-dda86afe})

[comment]: # ({4b96ca07-096d332c})
##### Server/proxy

Se declarado como obrigatório, o software/biblioteca exigido é estritamente necessário.
Os opcionais são necessários para suportar alguma função específica.

|Requisito|Status obrigatório|Descrição|
|--|-|-------|
|*libpcre/libpcre2*|Um dos|A biblioteca PCRE/PCRE2 é necessária para suporte a [Expressão Regular Compatível com Perl](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions) (PCRE).<br>O nome pode variar dependendo da distribuição GNU/Linux, por exemplo, 'libpcre3' ou 'libpcre1'. PCRE v8.x e PCRE2 v10.x são suportados.|
|*libevent*|Sim|Necessário para comunicação entre processos. Versão 2.0.10 ou superior (desde o Zabbix 7.0.4; 1.4 antes disso).|
|*libevent-pthreads*|^|Necessário para comunicação entre processos.|
|*libpthread*|^|Necessário para suporte a mutex e bloqueio de leitura-escrita (pode fazer parte da libc).|
|*libresolv*|^|Necessário para resolução de DNS (pode fazer parte da libc).|
|*libiconv*|^|Necessário para conversão de codificação/formato de texto (pode fazer parte da libc). Obrigatório para o Zabbix server no Linux.|
|*libz*|^|Necessário para suporte a compressão.|
|*libm*|^|Biblioteca matemática. Necessária apenas para o Zabbix server.|
|*libmysqlclient*|Um dos|Necessário se o MySQL for usado.|
|*libmariadb*|^|Necessário se o MariaDB for usado.|
|*libclntsh*|^|Necessário se o Oracle for usado; a versão do *libclntsh* deve corresponder ou ser superior à versão do banco de dados Oracle utilizado.|
|*libpq5*|^|Necessário se o PostgreSQL for usado; a versão do *libpq5* deve corresponder ou ser superior à versão do banco de dados PostgreSQL utilizado.|
|*libsqlite3*|^|Necessário se o SQLite for usado. Necessário apenas para o Zabbix proxy.|
|*libOpenIPMI*|Não|Necessário para suporte a IPMI. Necessário apenas para o Zabbix server.|
|*libssh2* ou *libssh*|^|Necessário para [verificações SSH](/manual/config/items/itemtypes/ssh_checks#overview). Versão 1.0 ou superior (libssh2); 0.9.0 ou superior (libssh).|
|*libcurl*|^|Necessário para os seguintes recursos:<br>- [Monitoramento web](/manual/web_monitoring), [Monitoramento VMware](/manual/vm_monitoring) e itens [HTTP agent](/manual/config/items/itemtypes/http) (para todos: versão 7.19.1 ou superior);<br>- Itens Zabbix agent [web.page.\*](/manual/config/items/itemtypes/zabbix_agent#web.page.get) (versão 7.19.1 ou superior; veja também os requisitos do [agent](#agent));<br>- [Autenticação SMTP](/manual/config/notifications/media/email#configuration) (versão 7.20.0 ou superior);<br>- [Elasticsearch](/manual/appendix/install/elastic_search_setup) (versão 7.28.0 ou superior).<br>É recomendada a versão 7.28.0 ou superior para todos os recursos.<br>Para usar recursos atualizados do cURL para itens `web.page.*`, reinicie o Zabbix server/proxy.<br>Para autenticação SMTP, use o pacote `libcurl-full` em tempo de execução.|
|*libxml2*|^|Necessário para monitoramento VMware e pré-processamento XML XPath.|
|*net-snmp*|^|Necessário para suporte a SNMP. Versão 5.3.0 ou superior.<br> O suporte a protocolos de criptografia forte (AES192/AES192C, AES256/AES256C) está disponível a partir da biblioteca net-snmp 5.8; em sistemas baseados em RHEL 8+ recomenda-se usar net-snmp 5.8.15 ou superior.|
|*libunixodbc*|^|Necessário para monitoramento de banco de dados.|
|*libgnutls* ou *libopenssl*|^|Necessário ao usar [criptografia](/manual/encryption#compiling_zabbix_with_encryption_support).<br>Versões mínimas: *libgnutls* - 3.1.18, *libopenssl* - 1.0.1|
|*libldap*|^|Necessário para suporte a LDAP.|
|*fping*|^|Necessário para [itens ICMP ping](/manual/config/items/itemtypes/simple_checks#icmp_pings).|
|*c-ares*|^|Necessário para resolução assíncrona de DNS se o Zabbix for configurado com a opção `--with-ares`. Caso contrário, *libevent* será usado.<br>Suportado desde o Zabbix 7.0.11; versão mínima: 1.16.0|

[comment]: # ({/4b96ca07-096d332c})

[comment]: # ({9f57b396-800c8308})
##### Agent

|Requisito|Status obrigatório|Descrição|
|--|-|-------|
|*libpcre/libpcre2*|Um dos|A biblioteca PCRE/PCRE2 é necessária para suporte a [Expressão Regular Compatível com Perl](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions) (PCRE).<br>A nomenclatura pode variar dependendo da distribuição GNU/Linux, por exemplo, 'libpcre3' ou 'libpcre1'. PCRE v8.x e PCRE2 v10.x são suportados.<br>Necessário para monitoramento de log. Também é necessário no Windows.|
|*libpthread*|Sim|Necessário para suporte a mutex e bloqueio de leitura-escrita (pode fazer parte do libc). Não é necessário no Windows.|
|*libresolv*|^|Necessário para resolução de DNS (pode fazer parte do libc). Não é necessário no Windows.|
|*libiconv*|^|Necessário para conversão de codificação/formato de texto para UTF-8 em itens de log, conteúdo de arquivo, regex de arquivo e itens regmatch (pode fazer parte do libc). Não é necessário no Windows.|
|*libgnutls* ou *libopenssl*|Não|Necessário se estiver usando [criptografia](/manual/encryption#compiling_zabbix_with_encryption_support).<br>Versões mínimas: *libgnutls* - 3.1.18, *libopenssl* - 1.0.1<br>No Microsoft Windows, é necessário o OpenSSL 1.1.1 ou superior.|
|*libldap*|^|Necessário se o LDAP for usado. Não é suportado no Windows.|
|*libcurl*|^|Necessário para suporte estendido aos itens [web.page.\*](/manual/config/items/itemtypes/zabbix_agent#web.page.get) do agent Zabbix.<br>Sem o libcurl, a funcionalidade básica está disponível (por exemplo, web.page.get\[http://example.com\]). Com o libcurl, o agent suporta recursos adicionais, como URLs HTTP com credenciais (por exemplo, http://user:password@example.com) e URLs HTTPS.<br>É necessária a versão 7.19.1 ou superior (7.28.0 ou superior é recomendada).<br>Para usar recursos atualizados do cURL, reinicie o agent Zabbix.|
|*libmodbus*|^|Necessário apenas se o monitoramento Modbus for usado.<br>Versão 3.0 ou superior.|

[comment]: # ({/9f57b396-800c8308})

[comment]: # ({916f997e-4aa86212})
##### Agent 2

|Requisito|Status obrigatório|Descrição|
|--|-|-------|
|*Go*|Sim|Necessário para compilar o Zabbix agent 2 e seus plugins a partir do código-fonte.<br>Go 1.24.10 ou posterior é suportado. Veja [go.dev](https://go.dev/doc/install) para instruções de instalação.<br>As bibliotecas Go usadas pelo Zabbix agent 2 e seus plugins estão listadas no repositório Git do Zabbix (as bibliotecas marcadas como `indirect` no repositório são dependências de outras bibliotecas necessárias):<br>- [Zabbix agent 2](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/src/go/go.mod?at=refs%2Fheads%2Frelease%2F7.0)<br>- [Suporte a plugin](https://git.zabbix.com/projects/AP/repos/plugin-support/browse/go.mod?at=refs%2Fheads%2Frelease%2F7.0)<br>- [PostgreSQL](https://git.zabbix.com/projects/AP/repos/postgresql/browse/go.mod?at=refs%2Fheads%2Frelease%2F7.0)<br>- [MongoDB](https://git.zabbix.com/projects/AP/repos/mongodb/browse/go.mod?at=refs%2Fheads%2Frelease%2F7.0)<br>- [MSSQL](https://git.zabbix.com/projects/AP/repos/mssql/browse/go.mod?at=refs%2Fheads%2Frelease%2F7.0)<br>- [Ember+](https://git.zabbix.com/projects/AP/repos/ember-plus/browse/go.mod?at=refs%2Fheads%2Frelease%2F7.0)<br>- [Plugin de exemplo](https://git.zabbix.com/projects/AP/repos/example/browse/go.mod?at=refs%2Fheads%2Frelease%2F7.0)|
|*libpcre/libpcre2*|Um dos|A biblioteca PCRE/PCRE2 é necessária para suporte a [Expressão Regular Compatível com Perl](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions) (PCRE).<br>O nome pode variar dependendo da distribuição GNU/Linux, por exemplo, 'libpcre3' ou 'libpcre1'. PCRE v8.x e PCRE2 v10.x são suportados.<br>Necessário para monitoramento de logs. Também é necessário no Windows.|
|*libopenssl*|Não|Necessário ao usar criptografia.<br>OpenSSL 1.0.1 ou posterior é necessário em plataformas UNIX.<br>A biblioteca OpenSSL deve ter suporte a PSK habilitado. LibreSSL não é suportado.<br>Em sistemas Microsoft Windows, OpenSSL 1.1.1 ou posterior é necessário.|

[comment]: # ({/916f997e-4aa86212})

[comment]: # ({5a0b77fe-3481c090})
##### Serviço web

A versão estável mais recente do Google Chrome é suportada para gerar relatórios agendados usando o serviço web do Zabbix.

A versão do Go necessária para compilar o serviço web corresponde à utilizada para o [Zabbix agent 2](#agent-2).

[comment]: # ({/5a0b77fe-3481c090})

[comment]: # ({941b8937-149075a3})
##### Java gateway

Se você obteve o Zabbix a partir do repositório fonte ou de um arquivo compactado, então as dependências necessárias já estão incluídas na árvore de fontes.

Se você obteve o Zabbix a partir do pacote da sua distribuição, então as dependências necessárias já são fornecidas pelo sistema de empacotamento.

Em ambos os casos acima, o software está pronto para ser usado e nenhum download adicional é necessário.

Se, no entanto, você desejar fornecer suas próprias versões dessas dependências (por exemplo, se estiver preparando um pacote para alguma distribuição Linux), abaixo está a lista de versões de bibliotecas com as quais o Java gateway é conhecido por funcionar.
O Zabbix pode funcionar com outras versões dessas bibliotecas também.

A tabela a seguir lista os arquivos JAR que atualmente acompanham o Java gateway no código original:

|Biblioteca|Status obrigatório|Versão incluída|Comentários|
|--|-|-|------|
|[android-json](https://mvnrepository.com/artifact/com.vaadin.external.google/android-json)|Sim|4.3r1|JSON (JavaScript Object Notation) é um formato leve de intercâmbio de dados. Esta é a implementação Android compatível com org.json extraída do Android SDK.|
|[logback-classic](https://mvnrepository.com/artifact/ch.qos.logback/logback-classic)|^|1.5.16| |
|[logback-core](https://mvnrepository.com/artifact/ch.qos.logback/logback-core)|^|1.5.16| |
|[slf4j-api](https://mvnrepository.com/artifact/org.slf4j/slf4j-api)|^|2.0.16| |

O Java gateway pode ser compilado usando tanto o Oracle Java quanto o OpenJDK de código aberto (versão 1.6 ou superior).
Os pacotes fornecidos pelo Zabbix são compilados usando o OpenJDK.
A tabela a seguir lista os pacotes OpenJDK usados para compilar os pacotes Zabbix por distribuição:

|Distribuição|Pacote OpenJDK|
|---|--------|
|AlmaLinux 9|`java-11-openjdk-devel` (amd64: 11.0.19.0.7-4; arm64: 11.0.20.0.8-3)|
|AlmaLinux 8|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.332.b09-2; arm64: 1.8.0.382.b05-2)|
|Amazon Linux 2023|`java-22-amazon-corretto-devel` (amd64, arm64: 22.0.2+9-1)|
|CentOS Stream 9|`java-11-openjdk-devel` (amd64, arm64: 11.0.18.0.10-3)|
|CentOS Stream 8|`java-1.8.0-openjdk-devel` (amd64, arm64: 1.8.0.362.b08-3)|
|CentOS 7|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.282.b08-1)|
|Debian 12|`default-jdk-headless` (amd64, arm64: 2:1.17-74)|
|Debian 11|`default-jdk-headless` (amd64: 2:1.11-72)|
|OpenSUSE Leap 15|`java-17-openjdk-devel` (amd64: 17.0.5.0-150400.3.9.3; arm64: 17.0.8.0-150400.3.27.1)|
|Oracle Linux 9|`java-11-openjdk-devel` (amd64: 11.0.19.0.7-4.0.1; arm64: 11.0.20.0.8-2.0.1)|
|Oracle Linux 8|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.372.b07-4.0.1); `java-11-openjdk-devel` (arm64: 11.0.20.0.8-3.0.1)|
|Oracle Linux 7|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.282.b08-1)|
|Raspberry Pi OS 12|`default-jdk-headless` (arm64, armhf: 2:1.17-74)|
|Raspberry Pi OS 11|`default-jdk-headless` (arm64: 2:1.11-72; armhf: 2:1.11-72+b4)|
|RHEL 9|`java-11-openjdk-devel` (amd64: 11.0.19.0.7-4; arm64: 11.0.20.0.8-3)|
|RHEL 8|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.372.b07-4; arm64: 1.8.0.382.b05-2)|
|RHEL 7|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.282.b08-1)|
|Rocky Linux 9|`java-11-openjdk-devel` (amd64: 11.0.19.0.7-4; arm64: 11.0.20.0.8-3)|
|Rocky Linux 8|`java-1.8.0-openjdk-devel` (amd64: 1.8.0.372.b07-4; arm64: 1.8.0.382.b05-2)|
|SLES 15|`java-17-openjdk-devel` (amd64: 17.0.5.0-150400.3.9.3; arm64: 17.0.8.0-150400.3.27.1)|
|Ubuntu 24.04|`default-jdk-headless` (amd64, arm64: 2:1.21-75+exp1)|
|Ubuntu 22.04|`default-jdk-headless` (amd64, arm64: 2:1.11-72build2)|
|Ubuntu 20.04|`default-jdk-headless` (amd64, arm64: 2:1.11-72)|

[comment]: # ({/941b8937-149075a3})

[comment]: # ({77b8472e-c8024c35})
#### Números de portas padrão

A seguinte lista de portas abertas por componente é aplicável para a configuração padrão:

|Componente Zabbix|Número da porta|Protocolo|Tipo de conexão|
|-------|-------|-------|-------|
|Zabbix agent|10050|TCP|sob demanda|
|Zabbix agent 2|10050|TCP|sob demanda|
|Zabbix server|10051|TCP|sob demanda|
|Zabbix proxy|10051|TCP|sob demanda|
|Zabbix Java gateway|10052|TCP|sob demanda|
|Zabbix web service|10053|TCP|sob demanda|
|Zabbix frontend|80|HTTP|sob demanda|
|^|443|HTTPS|sob demanda|
|Zabbix trapper|10051 |TCP| sob demanda|

::: noteclassic
Os números das portas devem ser abertos no firewall para permitir as comunicações do Zabbix.
Conexões TCP de saída geralmente não requerem configurações explícitas de firewall.
:::

[comment]: # ({/77b8472e-c8024c35})

[comment]: # ({b4905495-1d73b238})
#### Tamanho do banco de dados

Os dados de configuração do Zabbix requerem uma quantidade fixa de espaço em disco e não crescem muito.

O tamanho do banco de dados do Zabbix depende principalmente dessas variáveis, que definem a quantidade de dados históricos armazenados:

-   Número de valores processados por segundo

Este é o número médio de novos valores que o Zabbix server recebe a cada segundo.
Por exemplo, se tivermos 3000 items para monitoramento com uma taxa de atualização de 60 segundos, o número de valores por segundo é calculado como 3000/60 = **50**.

Isso significa que 50 novos valores são adicionados ao banco de dados do Zabbix a cada segundo.

-   Configurações do housekeeper para histórico

O Zabbix mantém os valores por um período fixo de tempo, normalmente várias semanas ou meses.
Cada novo valor requer uma certa quantidade de espaço em disco para dados e índice.

Portanto, se quisermos manter 30 dias de histórico e recebermos 50 valores por segundo, o número total de valores será em torno de (**30**\*24\*3600)\* **50** = 129.600.000, ou cerca de 130M de valores.

Dependendo do mecanismo de banco de dados usado, do tipo de valores recebidos (floats, inteiros, strings, arquivos de log, etc), o espaço em disco para manter um único valor pode variar de 40 bytes a centenas de bytes.
Normalmente é em torno de 90 bytes por valor para items numéricos^**2**^.
No nosso caso, isso significa que 130M de valores exigirão 130M \* 90 bytes = **10,9GB** de espaço em disco.

::: noteclassic
O tamanho dos valores de items de texto/log é impossível de prever exatamente, mas você pode esperar cerca de 500 bytes por valor.
:::

-   Configuração do housekeeper para tendências

O Zabbix mantém um conjunto de valores máximo/mínimo/média/contagem de 1 hora para cada item na tabela **trends**.
Os dados são usados para tendências e gráficos de longo período.
O período de uma hora não pode ser personalizado.

O banco de dados do Zabbix, dependendo do tipo de banco de dados, requer cerca de 90 bytes para cada total.
Suponha que queremos manter dados de tendências por 5 anos.
Valores para 3000 items exigirão 3000\*24\*365\* **90** = **2,2GB** por ano, ou **11GB** para 5 anos.

-   Configurações do housekeeper para eventos

Cada evento do Zabbix requer aproximadamente 250 bytes de espaço em disco^**1**^.
É difícil estimar o número de eventos gerados pelo Zabbix diariamente.
No pior cenário, podemos supor que o Zabbix gera um evento por segundo.

Para cada evento recuperado, um registro event\_recovery é criado.
Normalmente, a maioria dos eventos será recuperada, então podemos assumir um registro event\_recovery por evento.
Isso significa mais 80 bytes por evento.

Opcionalmente, os eventos podem ter tags, cada registro de tag exigindo aproximadamente 100 bytes de espaço em disco^**1**^.
O número de tags por evento (\#tags) depende da configuração.
Portanto, cada um precisará de mais \#tags \* 100 bytes de espaço em disco.

Isso significa que, se quisermos manter 3 anos de eventos, isso exigiria 3\*365\*24\*3600\* (250+80+\#tags\*100) = **\~30GB**+\#tags\*100B de espaço em disco^**2**^.

::: noteclassic
^**1**^ Mais quando houver nomes de eventos, tags e valores não ASCII.<br>
^**2**^ As aproximações de tamanho são baseadas em MySQL e podem ser diferentes para outros bancos de dados.
:::

A tabela contém fórmulas que podem ser usadas para calcular o espaço em disco necessário para o sistema Zabbix:

|Parâmetro|Fórmula para espaço em disco necessário (em bytes)|
|---------|------------------------------------------|
|*Configuração do Zabbix*|Tamanho fixo. Normalmente 10MB ou menos.|
|*Histórico*|dias\*(items/taxa de atualização)\*24\*3600\*bytes<br>items : número de items<br>dias : número de dias para manter o histórico<br>taxa de atualização : taxa de atualização média dos items<br>bytes : número de bytes necessários para manter um único valor, depende do mecanismo do banco de dados, normalmente \~90 bytes.|
|*Tendências*|dias\*(items/3600)\*24\*3600\*bytes<br>items : número de items<br>dias : número de dias para manter o histórico<br>bytes : número de bytes necessários para manter uma única tendência, depende do mecanismo do banco de dados, normalmente \~90 bytes.|
|*Eventos*|dias\*eventos\*24\*3600\*bytes<br>eventos : número de eventos por segundo. Um (1) evento por segundo no pior cenário.<br>dias : número de dias para manter o histórico<br>bytes : número de bytes necessários para manter um único evento, depende do mecanismo do banco de dados, normalmente \~330 + número médio de tags por evento \* 100 bytes.|

Portanto, o espaço total necessário em disco pode ser calculado como:

**Configuração + Histórico + Tendências + Eventos**

O espaço em disco NÃO será usado imediatamente após a instalação do Zabbix.
O tamanho do banco de dados crescerá e depois parará de crescer em algum momento, o que depende das configurações do housekeeper.

[comment]: # ({/b4905495-1d73b238})

[comment]: # ({9c205fa1-520ea0fa})
#### Sincronização de tempo

É muito importante ter o tempo do sistema preciso no servidor com o Zabbix em execução.
[ntpd](http://www.ntp.org/) é o daemon mais popular que sincroniza o tempo do host com o tempo de outras máquinas.
É altamente recomendável manter o tempo do sistema sincronizado em todos os sistemas
em que os componentes do Zabbix estão em execução.

[comment]: # ({/9c205fa1-520ea0fa})

[comment]: # ({ec5f1545-9e23ba76})
#### Requisitos de rede

A seguinte lista de portas abertas por componente é aplicável para a configuração padrão.

|Componentes|Porta|
|------------|---------------|
|Frontend|http na 80, https na 443|
|Server|10051 (para uso com proxy/agents ativos)|
|Proxy Ativo|10051|
|Proxy Passivo|10051|
|Agent2|10050|
|Trapper| |
|JavaGateway|10052|
|WebService|10053|

::: noteclassic
Os números das portas devem ser abertos no firewall para permitir comunicações externas com o Zabbix.
Conexões TCP de saída geralmente não requerem configurações explícitas de firewall.
:::

[comment]: # ({/ec5f1545-9e23ba76})
