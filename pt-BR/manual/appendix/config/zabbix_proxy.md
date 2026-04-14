[comment]: # attributes: notoc

[comment]: # ({452d5bc5-452d5bc5})
# 2 Zabbix proxy

[comment]: # ({/452d5bc5-452d5bc5})

[comment]: # ({c6016f2a-221978cc})
### Visão geral

Os parâmetros suportados pelo arquivo de configuração do Zabbix proxy (zabbix\_proxy.conf) estão listados nesta seção.

Os parâmetros são listados sem informações adicionais.
Clique no parâmetro para ver os detalhes completos.

|Parâmetro|Descrição|
|--|--------|
|[AllowRoot](#allowroot)|Permite que o proxy seja executado como 'root'.|
|[AllowUnsupportedDBVersions](#allowunsupporteddbversions)|Permite que o proxy funcione com versões de banco de dados não suportadas.|
|[CacheSize](#cachesize)|O tamanho do cache de configuração.|
|[ConfigFrequency](#configfrequency)|Este parâmetro está **obsoleto** (use ProxyConfigFrequency em vez disso).<br>Com que frequência o proxy recupera dados de configuração do Zabbix server em segundos.|
|[DataSenderFrequency](#datasenderfrequency)|O proxy enviará os dados coletados para o server a cada N segundos.|
|[DBHost](#dbhost)|O nome do host do banco de dados.|
|[DBName](#dbname)|O nome do banco de dados ou o caminho para o arquivo do banco de dados para SQLite3.|
|[DBPassword](#dbpassword)|A senha do banco de dados.|
|[DBPort](#dbport)|A porta do banco de dados quando não estiver usando o socket local.|
|[DBSchema](#dbschema)|O nome do schema do banco de dados. Usado para PostgreSQL.|
|[DBSocket](#dbsocket)|O caminho para o arquivo de socket do MySQL.|
|[DBUser](#dbuser)|O usuário do banco de dados.|
|[DBTLSConnect](#dbtlsconnect)|Definir esta opção para o valor especificado força o uso de uma conexão TLS com o banco de dados.|
|[DBTLSCAFile](#dbtlscafile)|O caminho completo de um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do banco de dados.|
|[DBTLSCertFile](#dbtlscertfile)|O caminho completo de um arquivo contendo o certificado do Zabbix proxy para autenticação no banco de dados.|
|[DBTLSKeyFile](#dbtlskeyfile)|O caminho completo de um arquivo contendo a chave privada para autenticação no banco de dados.|
|[DBTLSCipher](#dbtlscipher)|A lista de cifras de criptografia que o Zabbix proxy permite para protocolos TLS até o TLS v1.2. Suportado apenas para MySQL.|
|[DBTLSCipher13](#dbtlscipher13)|A lista de cifras de criptografia que o Zabbix proxy permite para o protocolo TLS v1.3. Suportado apenas para MySQL, a partir da versão 8.0.16.|
|[DebugLevel](#debuglevel)|O nível de debug.|
|[EnableRemoteCommands](#enableremotecommands)|Se comandos remotos do Zabbix server são permitidos.|
|[ExternalScripts](#externalscripts)|O local dos scripts externos.|
|[Fping6Location](#fping6location)|O local do fping6.|
|[FpingLocation](#fpinglocation)|O local do fping.|
|[HistoryCacheSize](#historycachesize)|O tamanho do cache de histórico.|
|[HistoryIndexCacheSize](#historyindexcachesize)|O tamanho do cache de índice de histórico.|
|[Hostname](#hostname)|Um nome de proxy exclusivo e sensível a maiúsculas e minúsculas.|
|[HostnameItem](#hostnameitem)|O item usado para definir o Hostname se ele estiver indefinido.|
|[HousekeepingFrequency](#housekeepingfrequency)|Com que frequência o Zabbix executará o procedimento de housekeeping em horas.|
|[Include](#include)|Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.|
|[JavaGateway](#javagateway)|O endereço IP (ou nome do host) do Zabbix Java gateway.|
|[JavaGatewayPort](#javagatewayport)|A porta que o Zabbix Java gateway escuta.|
|[ListenBacklog](#listenbacklog)|O número máximo de conexões pendentes na fila TCP.|
|[ListenIP](#listenip)|Uma lista de endereços IP separados por vírgula nos quais o trapper deve escutar.|
|[ListenPort](#listenport)|A porta de escuta para o trapper.|
|[LoadModule](#loadmodule)|O módulo a ser carregado na inicialização do proxy.|
|[LoadModulePath](#loadmodulepath)|O caminho completo para o local dos módulos do proxy.|
|[LogFile](#logfile)|O nome do arquivo de log.|
|[LogFileSize](#logfilesize)|O tamanho máximo do arquivo de log.|
|[LogRemoteCommands](#logremotecommands)|Habilita o registro de comandos shell executados como avisos.|
|[LogSlowQueries](#logslowqueries)|Por quanto tempo uma consulta ao banco de dados pode demorar antes de ser registrada.|
|[LogType](#logtype)|O tipo de saída do log.|
|[MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller)|O número máximo de verificações assíncronas que podem ser executadas de uma vez por cada HTTP agent poller, agent poller ou SNMP poller.|
|[PidFile](#pidfile)|O nome do arquivo PID.|
|[ProxyBufferMode](#proxybuffermode)|Especifica o mecanismo de armazenamento de dados de histórico, descoberta e autoregistro (disco/memória/híbrido).|
|[ProxyConfigFrequency](#proxyconfigfrequency)|Com que frequência o proxy recupera dados de configuração do Zabbix server em segundos.|
|[ProxyLocalBuffer](#proxylocalbuffer)|O proxy manterá os dados localmente por N horas, mesmo que os dados já tenham sido sincronizados com o server.|
|[ProxyMemoryBufferAge](#proxymemorybufferage)|A idade máxima dos dados no buffer de memória do proxy em segundos.|
|[ProxyMemoryBufferSize](#proxymemorybuffersize)|O tamanho do cache de memória compartilhada para dados de histórico, descoberta e autoregistro coletados.|
|[ProxyMode](#proxymode)|O modo de operação do proxy (ativo/passivo).|
|[ProxyOfflineBuffer](#proxyofflinebuffer)|O proxy manterá os dados por N horas em caso de falta de conectividade com o Zabbix server.|
|[Server](#server)|Se ProxyMode estiver definido como modo ativo: endereço IP ou nome DNS do Zabbix server (endereço:porta) ou cluster (endereço:porta;endereço2:porta) para obter dados de configuração e enviar dados.<br>Se ProxyMode estiver definido como modo passivo: lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS do Zabbix server.|
|[SNMPTrapperFile](#snmptrapperfile)|O arquivo temporário usado para passar dados do daemon SNMP trap para o proxy.|
|[SocketDir](#socketdir)|O diretório para armazenar os sockets IPC usados pelos serviços internos do Zabbix.|
|[SourceIP](#sourceip)|O endereço IP de origem.|
|[SSHKeyLocation](#sshkeylocation)|O local das chaves públicas e privadas para verificações e ações SSH.|
|[SSLCertLocation](#sslcertlocation)|O local dos arquivos de certificado do cliente SSL para autenticação do cliente.|
|[SSLKeyLocation](#sslkeylocation)|O local dos arquivos de chave privada SSL para autenticação do cliente.|
|[SSLCALocation](#sslcalocation)|Substitui o local dos arquivos da autoridade certificadora (CA) para verificação do certificado do server SSL.|
|[StartAgentPollers](#startagentpollers)|O número de instâncias pré-iniciadas de agent pollers assíncronos do Zabbix.|
|[StartBrowserPollers](#startbrowserpollers)|O número de instâncias pré-iniciadas de browser item pollers.|
|[StartDBSyncers](#startdbsyncers)|O número de instâncias pré-iniciadas de history syncers.|
|[StartDiscoverers](#startdiscoverers)|O número de instâncias pré-iniciadas de discovery workers.|
|[StartHTTPAgentPollers](#starthttpagentpollers)|O número de instâncias pré-iniciadas de HTTP agent pollers assíncronos.|
|[StartHTTPPollers](#starthttppollers)|O número de instâncias pré-iniciadas de HTTP pollers.|
|[StartIPMIPollers](#startipmipollers)|O número de instâncias pré-iniciadas de IPMI pollers.|
|[StartJavaPollers](#startjavapollers)|O número de instâncias pré-iniciadas de Java pollers.|
|[StartODBCPollers](#startodbcpollers)|O número de instâncias pré-iniciadas de ODBC pollers.|
|[StartPingers](#startpingers)|O número de instâncias pré-iniciadas de ICMP pingers.|
|[StartPollersUnreachable](#startpollersunreachable)|O número de instâncias pré-iniciadas de pollers para hosts inacessíveis (incluindo IPMI e Java).|
|[StartPollers](#startpollers)|O número de instâncias pré-iniciadas de pollers.|
|[StartPreprocessors](#startpreprocessors)|O número de instâncias pré-iniciadas de preprocessing workers.|
|[StartSNMPPollers](#startsnmppollers)|O número de instâncias pré-iniciadas de SNMP pollers assíncronos.|
|[StartSNMPTrapper](#startsnmptrapper)|Se definido como 1, um processo SNMP trapper será iniciado.|
|[StartTrappers](#starttrappers)|O número de instâncias pré-iniciadas de trappers.|
|[StartVMwareCollectors](#startvmwarecollectors)|O número de instâncias pré-iniciadas de VMware collector.|
|[StatsAllowedIP](#statsallowedip)|Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS de instâncias externas do Zabbix. A solicitação de estatísticas será aceita apenas dos endereços listados aqui.|
|[Timeout](#timeout)|Especifica por quanto tempo aguardar (em segundos) para estabelecer conexão e trocar dados com o Zabbix proxy, agent, serviço web e para verificações SNMP (exceto itens SNMP `walk[OID]` e `get[OID]`).|
|[TLSAccept](#tlsaccept)|Quais conexões de entrada aceitar do Zabbix server.|
|[TLSCAFile](#tlscafile)|O caminho completo de um arquivo contendo os certificados da(s) CA(s) de nível superior para verificação do certificado do peer, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCertFile](#tlscertfile)|O caminho completo de um arquivo contendo o certificado do server ou cadeia de certificados, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSCipherAll](#tlscipherall)|A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherAll13](#tlscipherall13)|A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.|
|[TLSCipherCert](#tlsciphercert)|A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherCert13](#tlsciphercert13)|A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.|
|[TLSCipherPSK](#tlscipherpsk)|A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2). Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSCipherPSK13](#tlscipherpsk13)|A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3. Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.|
|[TLSConnect](#tlsconnect)|Como o proxy deve se conectar ao Zabbix server.|
|[TLSCRLFile](#tlscrlfile)|O caminho completo de um arquivo contendo certificados revogados. Este parâmetro é usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSKeyFile](#tlskeyfile)|O caminho completo de um arquivo contendo a chave privada do proxy, usado para comunicações criptografadas entre componentes do Zabbix.|
|[TLSPSKFile](#tlspskfile)|O caminho completo de um arquivo contendo a chave pré-compartilhada do proxy, usado para comunicações criptografadas com o Zabbix server.|
|[TLSPSKIdentity](#tlspskidentity)|A string de identidade da chave pré-compartilhada, usada para comunicações criptografadas com o Zabbix server.|
|[TLSServerCertIssuer](#tlsservercertissuer)|O emissor do certificado do server permitido.|
|[TLSServerCertSubject](#tlsservercertsubject)|O assunto do certificado do server permitido.|
|[TmpDir](#tmpdir)|O diretório temporário.|
|[TrapperTimeout](#trappertimeout)|Especifica o tempo limite em segundos para: <br> - recuperação de dados de configuração do Zabbix server;<br> - execução de script global ou execução de comando remoto.|
|[UnavailableDelay](#unavailabledelay)|Com que frequência um host é verificado quanto à disponibilidade durante o período de indisponibilidade.|
|[UnreachableDelay](#unreachabledelay)|Com que frequência um host é verificado quanto à disponibilidade durante o período de inacessibilidade.|
|[UnreachablePeriod](#unreachableperiod)|Após quantos segundos de inacessibilidade tratar o host como indisponível.|
|[User](#user)|Reduz privilégios para um usuário específico e existente no sistema.|
|[Vault](#vault)|O provedor de vault.|
|[VaultDBPath](#vaultdbpath)|O local de onde as credenciais do banco de dados devem ser recuperadas por chaves.|
|[VaultPrefix](#vaultprefix)|Prefixo personalizado para o caminho ou consulta do vault.|
|[VaultTLSCertFile](#vaulttlscertfile)|O nome do arquivo de certificado SSL usado para autenticação do cliente.|
|[VaultTLSKeyFile](#vaulttlskeyfile)|O nome do arquivo de chave privada SSL usado para autenticação do cliente.|
|[VaultToken](#vaulttoken)|O token de autenticação do HashiCorp vault.|
|[VaultURL](#vaulturl)|A URL HTTP\[S\] do vault server.|
|[VMwareCacheSize](#vmwarecachesize)|O tamanho da memória compartilhada para armazenar dados do VMware.|
|[VMwareFrequency](#vmwarefrequency)|O atraso em segundos entre a coleta de dados de um único serviço VMware.|
|[VMwarePerfFrequency](#vmwareperffrequency)|O atraso em segundos entre a recuperação de estatísticas do contador de desempenho de um único serviço VMware.|
|[VMwareTimeout](#vmwaretimeout)|O número máximo de segundos que um vmware collector aguardará por uma resposta do serviço VMware.|
|[WebDriverURL](#webdriverurl)|A URL HTTP\[S\] da interface WebDriver.|

Todos os parâmetros não são obrigatórios, a menos que seja declarado explicitamente que o parâmetro é obrigatório.

Observe que:

-   Os valores padrão refletem os padrões do daemon, não os valores nos arquivos de configuração fornecidos.
-   O Zabbix suporta arquivos de configuração apenas na codificação UTF-8 sem [BOM](https://en.wikipedia.org/wiki/Byte_order_mark).
-   Comentários iniciados com "\#" são suportados apenas no início da linha.

[comment]: # ({/c6016f2a-221978cc})

[comment]: # ({8085875f-7bf44544})
### Detalhes do parâmetro

[comment]: # ({/8085875f-7bf44544})

[comment]: # ({93aea541-fc4d81ba})
##### AllowRoot

Permite que o proxy seja executado como 'root'.
Se desabilitado e o proxy for iniciado por 'root', o proxy tentará alternar para o usuário 'zabbix'.
Não tem efeito se iniciado sob um usuário comum.

Padrão: `0`<br>
Valores: 0 - não permitir; 1 - permitir

[comment]: # ({/93aea541-fc4d81ba})

[comment]: # ({3abe15c1-c26999ee})
##### AllowUnsupportedDBVersions

Permite que o proxy trabalhe com versões de banco de dados sem suporte.

Padrão: `0`<br>
Valores: 0 - não permitir; 1 - permitir

[comment]: # ({/3abe15c1-c26999ee})

[comment]: # ({25a3801c-317e46d4})
##### CacheSize

O tamanho do cache de configuração, em bytes.
O tamanho da memória compartilhada para armazenar dados de host e item.

Padrão: `32M`<br>
Intervalo: 128K-64G

[comment]: # ({/25a3801c-317e46d4})

[comment]: # ({7e94010c-a1148208})
##### ConfigFrequency

Este parâmetro está **obsoleto** (use ProxyConfigFrequency em seu lugar).<br>Com que frequência o proxy recupera os dados de configuração do servidor Zabbix em segundos.<br>Parâmetro de proxy ativo.
Ignorado para proxies passivos (veja o parâmetro ProxyMode).

Padrão: `3600`<br>
Intervalo: 1-604800

[comment]: # ({/7e94010c-a1148208})

[comment]: # ({b9cf0a68-797b5d4b})
##### DataSenderFrequency

O proxy enviará os dados coletados para o server a cada N segundos.
Observe que um proxy ativo ainda consultará o server Zabbix a cada segundo para tarefas de comando remoto.<br>Parâmetro de proxy ativo.
Ignorado para proxies passivos (veja o parâmetro ProxyMode).

Padrão: `1`<br>
Intervalo: 1-3600

[comment]: # ({/b9cf0a68-797b5d4b})

[comment]: # ({d8d921f2-68d91db6})
##### DBHost

O nome do host do banco de dados.<br>Com MySQL, `localhost` ou uma string vazia resulta no uso de um socket.
Com PostgreSQL, apenas uma string vazia resulta em uma tentativa de usar o socket.
Com [Oracle](/manual/appendix/install/oracle#connection_set_up), uma string vazia resulta no uso do método de conexão Net Service Name; nesse caso, considere usar a variável de ambiente TNS\_ADMIN para especificar o diretório do arquivo tnsnames.ora.

Padrão: `localhost`

[comment]: # ({/d8d921f2-68d91db6})

[comment]: # ({508901db-a63deb51})
##### DBName

O nome do banco de dados ou o caminho para o arquivo de banco de dados para SQLite3 (a arquitetura multi-processo do Zabbix não permite o uso de [in-memory database] (https://www.sqlite.org/inmemorydb.html), por exemplo, `:memory:`, `file::memory:?cache=shared` ou `file:memdb1?mode=memory&cache=shared`).<br>*Warning*: Não tente usar o mesmo banco de dados que o servidor Zabbix está usando.<br>Com o [Oracle](/manual/appendix/install/oracle#connection_set_up), se o método de conexão Net Service Name for usado, especifique o nome do serviço em tnsnames.ora ou defina-o como uma cadeia de caracteres vazia; defina a variável de ambiente TWO\_TASK se DBName for definido como uma cadeia de caracteres vazia.

Obrigatório: Sim

[comment]: # ({/508901db-a63deb51})

[comment]: # ({64d811f9-41ef1a35})
##### DBPassword

A senha do banco de dados.
Comente esta linha se nenhuma senha for usada.
Ignorado para SQLite.

[comment]: # ({/64d811f9-41ef1a35})

[comment]: # ({3b1457eb-4f65edaa})
##### DBPort

A porta do banco de dados quando não estiver usando o socket local.**^[1](zabbix_proxy#footnotes)^** Ignorado para SQLite.<br>Com [Oracle](/manual/appendix/install/oracle#connection_set_up), se o método de conexão Net Service Name for usado, este parâmetro será ignorado; o número da porta do arquivo tnsnames.ora será usado em vez disso.

Padrão para MySQL: `3306`

Padrão para PostgreSQL: `5432`

Intervalo: 1024-65535

[comment]: # ({/3b1457eb-4f65edaa})

[comment]: # ({63b5abd1-432321c5})
##### DBSchema

O nome do schema do banco de dados.
Usado para PostgreSQL.

[comment]: # ({/63b5abd1-432321c5})

[comment]: # ({53cb21f1-c1dbb854})
##### DBSocket

O caminho para o arquivo de socket do MySQL.**^[1](zabbix_proxy#footnotes)^**<br>A porta do banco de dados quando não estiver usando o socket local.
Ignorado para SQLite.

Padrão: `3306`

[comment]: # ({/53cb21f1-c1dbb854})

[comment]: # ({c9a46ae3-c2cec654})
##### DBUser

O usuário do banco de dados.
Ignorado para SQLite.

[comment]: # ({/c9a46ae3-c2cec654})

[comment]: # ({b665dd5c-c6670742})
##### DBTLSConnect

A configuração dessa opção força o uso da conexão TLS com o banco de dados:<br>*required* - conecta-se usando TLS<br>*verify\_ca* - conecta-se usando TLS e verifica o certificado<br>*verify\_full* - conecta-se usando TLS, verifica o certificado e verifica se a identidade do banco de dados especificada pelo DBHost corresponde ao seu certificado<br>No MySQL a partir da versão 5.7.11 e no PostgreSQL, há suporte para os seguintes valores: "required", "verify", "verify\_full".<br>No MariaDB, a partir da versão 10.2.6, há suporte para os valores "required" e "verify\_full".<br>Por padrão, nenhuma opção é definida e o comportamento depende da configuração do banco de dados.

[comment]: # ({/b665dd5c-c6670742})

[comment]: # ({cbc09c0c-fd8ea2b2})
##### DBTLSCAFile

O nome completo do caminho de um arquivo que contém os certificados da(s) CA(s) de nível superior para verificação do certificado do banco de dados.

Obrigatório: não (sim, se DBTLSConnect estiver definido como *verify\_ca* ou *verify\_full*)

[comment]: # ({/cbc09c0c-fd8ea2b2})

[comment]: # ({66290cd3-6ec7937a})
##### DBTLSCertFile

O nome completo do caminho de um arquivo que contém o certificado de proxy do Zabbix para autenticação no banco de dados.

[comment]: # ({/66290cd3-6ec7937a})

[comment]: # ({843ecedf-eda6649f})
##### DBTLSKeyFile

O nome completo do caminho de um arquivo que contém a chave privada para autenticação no banco de dados.

[comment]: # ({/843ecedf-eda6649f})

[comment]: # ({0624ac9f-150712b8})
##### DBTLSCipher

A lista de cifras de criptografia que o Zabbix proxy permite para protocolos TLS até o TLS v1.2.
Suportado apenas para MySQL.

[comment]: # ({/0624ac9f-150712b8})

[comment]: # ({4fdea46e-1594abd5})
##### DBTLSCipher13

A lista de conjuntos de cifras de criptografia que o Zabbix proxy permite para o protocolo TLS v1.3.
Suportado apenas para MySQL, a partir da versão 8.0.16.

[comment]: # ({/4fdea46e-1594abd5})

[comment]: # ({9c071f70-c65cefa5})
##### DebugLevel

Especifique o nível de depuração:<br>*0* - informações básicas sobre a inicialização e a interrupção dos processos do Zabbix<br>*1* - informações críticas;<br>*2* - informações sobre erros;<br>*3* - avisos;<br>*4* - para depuração (produz muitas informações);<br>*5* - depuração estendida (produz ainda mais informações).

Padrão: `3`<br>
Intervalo: 0-5

[comment]: # ({/9c071f70-c65cefa5})

[comment]: # ({5b4a4bfb-404189de})
##### EnableRemoteCommands

Se os comandos remotos do servidor Zabbix são permitidos.

Padrão: `0`<br>
Valores: 0 - não permitido; 1 - permitido

[comment]: # ({/5b4a4bfb-404189de})

[comment]: # ({79e29f6f-62d00bff})
##### ExternalScripts

O local dos scripts externos (depende da variável de instalação de tempo de compilação `datadir`).

Padrão: `/usr/local/share/zabbix/externalscripts`

[comment]: # ({/79e29f6f-62d00bff})

[comment]: # ({da063303-c6a5104d})
##### Fping6Location

O local do fping6.
Certifique-se de que o binário fping6 tenha propriedade root e o sinalizador SUID definido.
Deixe vazio ("Fping6Location=") se o seu utilitário fping for capaz de processar endereços IPv6.

Padrão: `/usr/sbin/fping6`

[comment]: # ({/da063303-c6a5104d})

[comment]: # ({7c42a8ee-1be0920c})
##### FpingLocation

O local do fping.
Certifique-se de que o binário fping tenha propriedade root e a flag SUID definida.

Padrão: `/usr/sbin/fping`

[comment]: # ({/7c42a8ee-1be0920c})

[comment]: # ({8ccd95a7-b516dcd6})
##### HistoryCacheSize

O tamanho do cache de histórico, em bytes.
O tamanho da memória compartilhada para armazenar dados de histórico.

Padrão: `16M`<br>
Intervalo: 128K-2G

[comment]: # ({/8ccd95a7-b516dcd6})

[comment]: # ({ae7f83b2-026e7a12})
##### HistoryIndexCacheSize

O tamanho do cache de índice de histórico, em bytes.
O tamanho da memória compartilhada para indexar os dados de histórico armazenados no cache de histórico.
O tamanho do cache de índice precisa de aproximadamente 100 bytes para armazenar em cache um item.

Padrão: `4M`<br>
Intervalo: 128K-2G

[comment]: # ({/ae7f83b2-026e7a12})

[comment]: # ({4878f298-6281710b})
##### Hostname

Um nome de proxy exclusivo e sensível a maiúsculas e minúsculas.
Certifique-se de que o nome do proxy seja conhecido pelo servidor.<br>Caracteres permitidos: alfanuméricos, '.', ' ', '\_' e '-'.
Comprimento máximo: 128

Padrão: Definido por HostnameItem

[comment]: # ({/4878f298-6281710b})

[comment]: # ({bd262bce-76df478d})
##### HostnameItem

O item usado para definir o Hostname se ele não estiver definido (isso será executado no proxy da mesma forma que em um agent).
Ignorado se Hostname estiver definido.<br>Não suporta UserParameters, contadores de desempenho ou aliases, mas suporta system.run\[\].

Padrão: system.hostname

[comment]: # ({/bd262bce-76df478d})

[comment]: # ({f9b9b895-44c82860})
##### HousekeepingFrequency

Com que frequência o Zabbix executará o procedimento de housekeeping (em horas).
Housekeeping é a remoção de informações desatualizadas do banco de dados.<br>*Nota*: Para reduzir a carga no início do proxy, o housekeeping é adiado por 30 minutos após o início do proxy.
Assim, se HousekeepingFrequency for 1, o primeiro procedimento de housekeeping após o início do proxy será executado após 30 minutos e será repetido a cada hora depois disso.<br>É possível desabilitar o housekeeping automático definindo HousekeepingFrequency como 0.
Neste caso, o procedimento de housekeeping só pode ser iniciado pela opção de controle em tempo de execução *housekeeper\_execute*.<br>Veja também as opções de [controle em tempo de execução](/manual/concepts/proxy#runtime-control).

Padrão: `1`<br>
Intervalo: 0-24

[comment]: # ({/f9b9b895-44c82860})

[comment]: # ({52da7eda-b4d0a8d4})
##### Include

Você pode incluir arquivos individuais ou todos os arquivos em um diretório no arquivo de configuração.<br>Para incluir apenas arquivos relevantes no diretório especificado, o caractere curinga asterisco é suportado para correspondência de padrões.<br>Veja [notas especiais](special_notes_include) sobre limitações.

Exemplo:

```default
Include=/absolute/path/to/config/files/*.conf
```

[comment]: # ({/52da7eda-b4d0a8d4})

[comment]: # ({14ee47f5-39256ab5})
##### JavaGateway

O endereço IP (ou nome do host) do Zabbix Java gateway.
Só é necessário se os pollers Java forem iniciados.

[comment]: # ({/14ee47f5-39256ab5})

[comment]: # ({9e49dbe0-d68c6bf4})
##### JavaGatewayPort

A porta em que o gateway Java do Zabbix escuta.

Padrão: `10052`<br>
Intervalo: 1024-32767

[comment]: # ({/9e49dbe0-d68c6bf4})

[comment]: # ({fcd70e26-8ac8d5c2})
##### ListenBacklog

O número máximo de conexões pendentes na fila TCP.<br>O valor padrão é uma constante codificada, que depende do sistema.<br>O valor máximo suportado depende do sistema; valores muito altos podem ser silenciosamente truncados para o "máximo especificado pela implementação".

Padrão: `SOMAXCONN`<br>
Intervalo: 0 - INT\_MAX

[comment]: # ({/fcd70e26-8ac8d5c2})

[comment]: # ({1baa7180-2f753245})
##### ListenIP

Uma lista de endereços IP delimitados por vírgulas nos quais o trapper deve escutar.<br>O trapper escutará em todas as interfaces de rede se esse parâmetro estiver ausente.

Padrão: `0.0.0.0`

[comment]: # ({/1baa7180-2f753245})

[comment]: # ({e2d7152a-8d927671})
##### ListenPort

A porta de escuta do trapper.

Padrão: `10051`<br>
Intervalo: 1024-32767

[comment]: # ({/e2d7152a-8d927671})

[comment]: # ({470713b0-0cc86b53})
##### LoadModule

O módulo a ser carregado na inicialização do proxy.
Os módulos são usados para estender a funcionalidade do proxy.
O módulo deve estar localizado no diretório especificado por LoadModulePath ou o caminho deve preceder o nome do módulo.
Se o caminho anterior for absoluto (começar com '/') então LoadModulePath será ignorado.<br>Formatos:<br>LoadModule=<module.so><br>LoadModule=<path/module.so><br>LoadModule=</abs\_path/module.so><br>É permitido incluir vários parâmetros LoadModule.

[comment]: # ({/470713b0-0cc86b53})

[comment]: # ({e6fb8a98-7cb0d475})
##### LoadModulePath

O caminho completo para o local dos módulos do proxy.
O padrão depende das opções de compilação.

[comment]: # ({/e6fb8a98-7cb0d475})

[comment]: # ({ce9b40ca-4c7ecf23})
##### LogFile

O nome do arquivo de registro.

Obrigatório: Sim, se LogType estiver definido como *file*; caso contrário, não

[comment]: # ({/ce9b40ca-4c7ecf23})

[comment]: # ({f7604f8f-13e6856d})
##### LogFileSize

O tamanho máximo de um arquivo de log em MB.<br>0 - desativa a rotação automática de logs.<br>*Nota*: Se o limite de tamanho do arquivo de log for atingido e a rotação do arquivo falhar, por qualquer motivo, o arquivo de log existente será truncado e iniciado novamente.

Padrão: `1`<br>
Intervalo: 0-1024

[comment]: # ({/f7604f8f-13e6856d})

[comment]: # ({12ab855e-333e6ac4})
##### LogRemoteCommands

Ative o registro em log dos comandos do shell executados como avisos.

Padrão: `0`<br>
Valores: 0 - desativado, 1 - ativado

[comment]: # ({/12ab855e-333e6ac4})

[comment]: # ({ae46be35-3d118128})
##### LogType

O tipo da saída de registro:<br>*file* - grava o registro no arquivo especificado pelo parâmetro LogFile;<br>*system* - grava o registro no syslog;<br>*console* - grava o registro na saída padrão.

Padrão: `file`

[comment]: # ({/ae46be35-3d118128})

[comment]: # ({f96fa106-c4c01b03})
##### LogSlowQueries

Quanto tempo uma consulta ao banco de dados pode levar antes de ser registrada (em milissegundos).<br>0 - não registrar consultas lentas.<br>Essa opção é ativada a partir de DebugLevel=3.

Padrão: `0`<br>
Intervalo: 0-3600000

[comment]: # ({/f96fa106-c4c01b03})

[comment]: # ({08cad744-8d21abb7})
##### MaxConcurrentChecksPerPoller
O número máximo de verificações assíncronas que podem ser executadas de uma vez por cada poller HTTP agent, agent poller ou SNMP poller.
Veja [StartHTTPAgentPollers](#starthttpagentpollers), [StartAgentPollers](#startagentpollers) e [StartSNMPPollers](#startsnmppollers).

Padrão: `1000`<br>
Intervalo: 1-1000

[comment]: # ({/08cad744-8d21abb7})

[comment]: # ({2305112e-3bbd77c8})
##### PidFile

O nome do arquivo PID.

Padrão: `/tmp/zabbix_proxy.pid`

[comment]: # ({/2305112e-3bbd77c8})

[comment]: # ({455836ee-92cc63b4})
##### ProxyBufferMode

Especifica o mecanismo de armazenamento de dados de histórico, descoberta de rede e auto-registro: *disk* - os dados são armazenados no banco de dados e enviados a partir do banco de dados; *memory* - os dados são armazenados na memória e enviados a partir da memória.
Se o buffer ficar sem memória, os dados antigos serão descartados.
Ao desligar, o buffer é descartado.
*hybrid* - o buffer do proxy normalmente funciona como no modo de memória até que fique sem memória ou o registro mais antigo exceda a idade configurada.
Se isso acontecer, o buffer é gravado no banco de dados e funciona como no modo de disco até que todos os dados tenham sido enviados e ele volte a funcionar com a memória novamente.
Ao desligar, o buffer de memória é gravado no banco de dados.

Veja também: [Buffer de memória do proxy](/manual/concepts/proxy#memory-buffer).

Padrão: `disk`<br>
Valores: disk; memory; hybrid

[comment]: # ({/455836ee-92cc63b4})

[comment]: # ({3990bdb0-1289de66})
##### ProxyConfigFrequency

Com que frequência o proxy recupera os dados de configuração do Zabbix server em segundos.<br>Parâmetro de proxy ativo.
Ignorado para proxies passivos (veja o parâmetro ProxyMode).

Padrão: `10`<br>
Intervalo: 1-604800

[comment]: # ({/3990bdb0-1289de66})

[comment]: # ({57b06e6c-a8e60c77})
##### ProxyLocalBuffer

O proxy manterá os dados localmente por N horas, mesmo que os dados já tenham sido sincronizados com o servidor.<br>Esse parâmetro pode ser usado se os dados locais forem usados por aplicativos de terceiros.

Padrão: `0`<br>
Faixa: 0-720

[comment]: # ({/57b06e6c-a8e60c77})

[comment]: # ({fee26225-f9a4db8a})
##### ProxyMemoryBufferAge

A idade máxima dos dados no buffer de memória do proxy, em segundos.
Quando ativado (diferente de zero) e os registros no buffer de memória do proxy são mais antigos, isso força o buffer do proxy a mudar para o modo de banco de dados até que todos os registros sejam enviados para o server.
Este parâmetro deve ser menor ou igual ao parâmetro ProxyOfflineBuffer.

Padrão: `0`<br>
Intervalo: 0;600-864000

[comment]: # ({/fee26225-f9a4db8a})

[comment]: # ({6da0c582-ff2de06f})
##### ProxyMemoryBufferSize

O tamanho do cache de memória compartilhada para dados de histórico, descoberta e autorregistro coletados, em bytes.
Se ativado (diferente de zero), o proxy manterá os dados de histórico, descoberta e autorregistro na memória, a menos que o cache esteja cheio ou os registros armazenados sejam mais antigos do que o definido em ProxyMemoryBufferAge.
Este parâmetro não pode ser usado junto com o parâmetro ProxyLocalBuffer.

Padrão: `0`<br>
Intervalo: 0;128K-2G

[comment]: # ({/6da0c582-ff2de06f})

[comment]: # ({72bca186-9ff179d3})
##### ProxyMode

O modo de operação do proxy.<br>0 - proxy no modo ativo<br>1 - proxy no modo passivo<br>*Observe* que dados de configuração (sensíveis) do proxy podem ficar disponíveis para partes que tenham acesso à porta trapper do Zabbix server ao usar um proxy ativo.
Isso é possível porque qualquer pessoa pode se passar por um proxy ativo e solicitar dados de configuração; a autenticação não ocorre.

Padrão: `0`<br>
Intervalo: 0-1

[comment]: # ({/72bca186-9ff179d3})

[comment]: # ({1ec92a93-de891fc0})
##### ProxyOfflineBuffer

O proxy manterá os dados por N horas em caso de falta de conectividade com o servidor Zabbix.<br>Os dados mais antigos serão perdidos.

Padrão: `1`<br>
Faixa: 1-720

[comment]: # ({/1ec92a93-de891fc0})

[comment]: # ({c8419a0b-a5cda34e})
##### Server

Se ProxyMode estiver definido como *modo ativo*:<br>Endereço IP ou nome DNS do Zabbix server (endereço:porta) ou [cluster](/manual/concepts/server/ha) (endereço:porta;endereço2:porta) para obter dados de configuração e enviar dados.<br>Se a porta não for especificada, a porta padrão será usada.<br>Os nós do cluster devem ser separados por ponto e vírgula.<br><br>Se ProxyMode estiver definido como *modo passivo*:<br>Lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS do Zabbix server.
As conexões recebidas serão aceitas apenas dos endereços listados aqui.
Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente.<br>'::/0' permitirá qualquer endereço IPv4 ou IPv6.
'0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.

Exemplo: 

```default
Server=127.0.0.1,192.168.1.0/24,::1,2001:db8::/32,zabbix.example.com
```

Obrigatório: sim

[comment]: # ({/c8419a0b-a5cda34e})

[comment]: # ({e15a3bf9-6984d380})
##### SNMPTrapperFile

Um arquivo temporário usado para passar dados do daemon de interceptação SNMP para o proxy.<br>Deve ser o mesmo que em zabbix\_trap\_receiver.pl ou no arquivo de configuração SNMPTT.

Padrão: `/tmp/zabbix_traps.tmp`

[comment]: # ({/e15a3bf9-6984d380})

[comment]: # ({a20391fc-8ab25b82})
##### SocketDir

O diretório para armazenar os soquetes IPC usados pelos serviços internos do Zabbix.

Padrão: `/tmp`

[comment]: # ({/a20391fc-8ab25b82})

[comment]: # ({cffde124-94ec4682})
##### SourceIP

O endereço IP de origem para:

-   conexões de saída para o Zabbix server
-   conexões sem agent (VMware, SSH, JMX, SNMP, Telnet e verificações simples)
-   conexões do HTTP agent
-   solicitações HTTP JavaScript de item de script
-   solicitações HTTP JavaScript de pré-processamento
-   conexões com o Vault

[comment]: # ({/cffde124-94ec4682})

[comment]: # ({a052566c-d3fc6fd2})
##### SSHKeyLocation

O local das chaves públicas e privadas para verificações e ações de SSH.

[comment]: # ({/a052566c-d3fc6fd2})

[comment]: # ({90f62c3d-752b95c3})
##### SSLCertLocation

O local dos arquivos de certificado do cliente SSL para autenticação do cliente.<br>Esse parâmetro é usado somente no monitoramento da Web.

[comment]: # ({/90f62c3d-752b95c3})

[comment]: # ({da3d2925-005ddd3a})
##### SSLKeyLocation

O local dos arquivos de chave privada SSL para autenticação do cliente.<br>Esse parâmetro é usado somente no monitoramento da Web.

[comment]: # ({/da3d2925-005ddd3a})

[comment]: # ({d8316f32-9e6c8051})
##### SSLCALocation

O local dos arquivos da autoridade certificadora (CA) para verificação do certificado SSL do servidor.<br>Observe que o valor deste parâmetro será definido como a opção CURLOPT\_CAPATH do libcurl.
Para versões do libcurl anteriores à 7.42.0, isso só tem efeito se o libcurl foi compilado para usar o OpenSSL.
Para mais informações, consulte a [página da web do cURL](http://curl.haxx.se/libcurl/c/CURLOPT_CAPATH.html).<br>Este parâmetro é usado no monitoramento web e na autenticação SMTP.

[comment]: # ({/d8316f32-9e6c8051})

[comment]: # ({4cb08605-5563dd3f})
##### StartAgentPollers
O número de instâncias pré-forked de agent [pollers](/manual/concepts/proxy#proxy_process_types_and_threads) do Zabbix.
Veja [MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/4cb08605-5563dd3f})

[comment]: # ({e33ded69-77e3bbd2})
##### StartBrowserPollers
O número de instâncias pré-forked de browser item [pollers](/manual/concepts/proxy#proxy-process-types-and-threads).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/e33ded69-77e3bbd2})

[comment]: # ({d78313b2-13933066})
##### StartDBSyncers

O número de instâncias pré-forked de [history syncers](/manual/concepts/proxy#proxy_process_types_and_threads).<br>*Nota*: Tenha cuidado ao alterar este valor, aumentá-lo pode causar mais problemas do que benefícios.

Padrão: `4`<br>
Intervalo: 1-100

[comment]: # ({/d78313b2-13933066})

[comment]: # ({d739f9e5-2d92ef95})
##### StartDiscoverers

O número de instâncias pré-forked de [trabalhadores de descoberta](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/d739f9e5-2d92ef95})

[comment]: # ({0684abb0-96160e05})
##### StartHTTPAgentPollers
O número de instâncias pré-forked de HTTP agent [pollers](/manual/concepts/proxy#proxy_process_types_and_threads).
Veja [MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/0684abb0-96160e05})

[comment]: # ({ff98a86c-4493a1db})
##### StartHTTPPollers

O número de instâncias pré-forked de [HTTP pollers](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/ff98a86c-4493a1db})

[comment]: # ({08084268-bff9bcdc})
##### StartIPMIPollers

O número de instâncias pré-forked de [IPMI pollers](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `0`<br>
Intervalo: 0-1000

[comment]: # ({/08084268-bff9bcdc})

[comment]: # ({aac1c3a8-9f5d0d89})
##### StartJavaPollers

O número de instâncias pré-forked de [Java pollers](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `0`<br>
Intervalo: 0-1000

[comment]: # ({/aac1c3a8-9f5d0d89})

[comment]: # ({2827b69b-e8b76471})
##### StartODBCPollers

O número de instâncias pré-forked de [ODBC pollers](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/2827b69b-e8b76471})

[comment]: # ({62837fe6-fa161a46})
##### StartPingers

O número de instâncias pré-forked de [ICMP pingers](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/62837fe6-fa161a46})

[comment]: # ({9a6b7777-eef37c0d})
##### StartPollersUnreachable

O número de instâncias pré-forked de [pollers para hosts inacessíveis](/manual/concepts/proxy#proxy_process_types_and_threads) (incluindo IPMI e Java).
Pelo menos um poller para hosts inacessíveis deve estar em execução se pollers regulares, IPMI ou Java forem iniciados.

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/9a6b7777-eef37c0d})

[comment]: # ({6b0f6249-9d7927c0})
##### StartPollers

O número de instâncias pré-forked de [pollers](/manual/concepts/proxy#proxy_process_types_and_threads).

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/6b0f6249-9d7927c0})

[comment]: # ({178d52f6-8e40eddf})
##### StartPreprocessors

O número de instâncias pré-iniciadas de threads de [worker](/manual/concepts/proxy#proxy_process_types_and_threads) de pré-processamento deve ser definido para não menos do que a contagem de núcleos de CPU disponíveis.
Mais workers devem ser definidos se o pré-processamento não for limitado pela CPU e tiver muitas solicitações de rede.

Padrão: `16` (antes do Zabbix 7.0.6: `3`)<br>
Intervalo: 1-1000

[comment]: # ({/178d52f6-8e40eddf})

[comment]: # ({ecddbab3-8bb450cd})
##### StartSNMPPollers
O número de instâncias pré-forked de SNMP [pollers](/manual/concepts/proxy#proxy_process_types_and_threads).
Veja [MaxConcurrentChecksPerPoller](#maxconcurrentchecksperpoller).

Padrão: `1`<br>
Intervalo: 0-1000

[comment]: # ({/ecddbab3-8bb450cd})

[comment]: # ({25e24065-43ff6725})
##### StartSNMPTrapper

Se definido como 1, um processo [SNMP trapper](/manual/concepts/proxy#proxy_process_types_and_threads) será iniciado.

Padrão: `0`<br>
Intervalo: 0-1

[comment]: # ({/25e24065-43ff6725})

[comment]: # ({2efee692-3943d442})
##### StartTrappers

O número de instâncias pré-forked de [trappers](/manual/concepts/proxy#proxy_process_types_and_threads).<br>Trappers aceitam conexões recebidas do Zabbix sender e agents ativos.

Padrão: `5`<br>
Intervalo: 0-1000

[comment]: # ({/2efee692-3943d442})

[comment]: # ({05444d80-3a4ddabb})
##### StartVMwareCollectors

O número de instâncias de [coletor VMware](/manual/concepts/proxy#proxy_process_types_and_threads) pré-forked.

Padrão: `0`<br>
Intervalo: 0-250

[comment]: # ({/05444d80-3a4ddabb})

[comment]: # ({ceb5836a-32b0fe66})
##### StatsAllowedIP

Uma lista de endereços IP separados por vírgula, opcionalmente na notação CIDR, ou nomes DNS de instâncias externas do Zabbix.
A solicitação de estatísticas será aceita apenas dos endereços listados aqui.
Se este parâmetro não for definido, nenhuma solicitação de estatísticas será aceita.<br>Se o suporte a IPv6 estiver habilitado, então '127.0.0.1', '::127.0.0.1', '::ffff:127.0.0.1' são tratados igualmente e '::/0' permitirá qualquer endereço IPv4 ou IPv6.
'0.0.0.0/0' pode ser usado para permitir qualquer endereço IPv4.

Exemplo:

```default
StatsAllowedIP=127.0.0.1,192.168.1.0/24,::1,2001:db8::/32,zabbix.example.com
```

[comment]: # ({/ceb5836a-32b0fe66})

[comment]: # ({bb2b9a87-136f6bfe})
##### Timeout

Especifica quanto tempo esperar (em segundos) para estabelecer conexão e trocar dados com o Zabbix server, agent, serviço web e verificações SNMP legadas (número OID único ou string).

Este parâmetro define a duração para várias operações de comunicação:

-   Execução de comando remoto no Zabbix agent
-   Execução de comando SSH / Telnet
-   Reagendamento de items quando a interface IPMI se torna indisponível
-   Envio de resposta ao Zabbix server ao falhar na troca de dados devido a problemas de direitos ou criptografia
-   Prazo para sockets IPC assíncronos e opções de controle de tempo de execução
-   Solicitações DNS do poller assíncrono
-   Resposta para heartbeat de verificação ativa
-   Recuperação de dados (valores) do Zabbix agent de agents ativos
-   Recuperação de dados do Zabbix sender
-   Envio da lista de verificações ativas para o Zabbix agent

Este timeout **não** será usado para aquelas verificações que possuem configurações de [timeout flexível](/manual/config/items/item#item-timeout) definidas no frontend (em nível global, proxy ou por item).
Por exemplo, items SNMP `walk[OID]` e `get[OID]` usam o timeout configurado no frontend; verificações SNMP legadas ainda usam o valor de timeout do server.


Padrão: `3`<br>
Intervalo: 1-30

[comment]: # ({/bb2b9a87-136f6bfe})

[comment]: # ({a0d86fee-b2420c82})
##### TLSAccept

Quais conexões de entrada aceitar do Zabbix server.
Usado para proxy passivo, ignorado em proxy ativo.
Vários valores podem ser especificados, separados por vírgula:<br>*unencrypted* - aceitar conexões sem criptografia (padrão)<br>*psk* - aceitar conexões com TLS e uma chave pré-compartilhada (PSK)<br>*cert* - aceitar conexões com TLS e um certificado

Obrigatório: sim para proxy passivo, se parâmetros de certificado TLS ou PSK forem definidos (mesmo para conexão *unencrypted*); caso contrário, não

[comment]: # ({/a0d86fee-b2420c82})

[comment]: # ({ab7b9064-a1178240})
##### TLSCAFile

O nome completo do caminho de um arquivo que contém os certificados da(s) CA(s) de nível superior para verificação de certificados de pares, usados para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/ab7b9064-a1178240})

[comment]: # ({48468901-a8ec843d})
##### TLSCertFile
O nome completo do caminho de um arquivo que contém o certificado de proxy ou a cadeia de certificados, usado para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/48468901-a8ec843d})

[comment]: # ({84033417-c9ea574f})
##### TLSCipherAll

A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo:

```default
TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

[comment]: # ({/84033417-c9ea574f})

[comment]: # ({f7176746-985d238a})
##### TLSCipherAll13

A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado e PSK.

Exemplo para GnuTLS: 

```default
NONE:+VERS-TLS1.2:+ECDHE-RSA:+RSA:+ECDHE-PSK:+PSK:+AES-128-GCM:+AES-128-CBC:+AEAD:+SHA256:+SHA1:+CURVE-ALL:+COMP-NULL::+SIGN-ALL:+CTYPE-X.509
```

Exemplo para OpenSSL: 

```default
EECDH+aRSA+AES128:RSA+aRSA+AES128:kECDHEPSK+AES128:kPSK+AES128
```

[comment]: # ({/f7176746-985d238a})

[comment]: # ({00c9e2e3-ccd8c768})
##### TLSCipherCert

A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

Exemplo para GnuTLS:

```default
NONE:+VERS-TLS1.2:+ECDHE-RSA:+RSA:+AES-128-GCM:+AES-128-CBC:+AEAD:+SHA256:+SHA1:+CURVE-ALL:+COMP-NULL:+SIGN-ALL:+CTYPE-X.509
```

Exemplo para OpenSSL:

```default
EECDH+aRSA+AES128:RSA+aRSA+AES128
```

[comment]: # ({/00c9e2e3-ccd8c768})

[comment]: # ({fdf185a8-d746a953})
##### TLSCipherCert13

A string de cifra para OpenSSL 1.1.1 ou mais recente em TLS 1.3.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em certificado.

[comment]: # ({/fdf185a8-d746a953})

[comment]: # ({c201c168-5d6b530a})
##### TLSCipherPSK

A string de prioridade do GnuTLS ou a string de cifra do OpenSSL (TLS 1.2).
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.

Exemplo para GnuTLS: 

```default
NONE:+VERS-TLS1.2:+ECDHE-PSK:+PSK:+AES-128-GCM:+AES-128-CBC:+AEAD:+SHA256:+SHA1:+CURVE-ALL:+COMP-NULL:+SIGN-ALL
```

Exemplo para OpenSSL: 

```default
kECDHEPSK+AES128:kPSK+AES128
```

[comment]: # ({/c201c168-5d6b530a})

[comment]: # ({c74deda4-afe5c125})
##### TLSCipherPSK13

A string de cifra para OpenSSL 1.1.1 ou mais recente no TLS 1.3.
Substitui os critérios padrão de seleção de ciphersuite para criptografia baseada em PSK.

Exemplo:

```default
TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256
```

[comment]: # ({/c74deda4-afe5c125})

[comment]: # ({bade3c9e-b6a5938b})
##### TLSConnect

Como o proxy deve se conectar ao Zabbix server.
Usado para proxy ativo, ignorado em proxy passivo.
Apenas um valor pode ser especificado:<br>*unencrypted* - conectar sem criptografia (padrão)<br>*psk* - conectar usando TLS e uma chave pré-compartilhada (PSK)<br>*cert* - conectar usando TLS e um certificado

Obrigatório: sim para proxy ativo, se os parâmetros de certificado TLS ou PSK estiverem definidos (mesmo para conexão *unencrypted*); caso contrário, não

[comment]: # ({/bade3c9e-b6a5938b})

[comment]: # ({86c3fae2-4ff06d66})
##### TLSCRLFile

O caminho completo de um arquivo contendo certificados revogados.
Este parâmetro é usado para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/86c3fae2-4ff06d66})

[comment]: # ({4a3bd5a8-2cc39b48})
##### TLSKeyFile

O nome completo do caminho de um arquivo que contém a chave privada do proxy, usada para comunicações criptografadas entre os componentes do Zabbix.

[comment]: # ({/4a3bd5a8-2cc39b48})

[comment]: # ({0f141bf6-0f2bf96e})
##### TLSPSKFile

O nome completo do caminho de um arquivo que contém a chave pré-compartilhada do proxy, usada para comunicações criptografadas com o servidor Zabbix.

[comment]: # ({/0f141bf6-0f2bf96e})

[comment]: # ({92d3eff0-b57e989d})
##### TLSPSKIdentity

A string de identidade da chave pré-compartilhada, usada para comunicações criptografadas com o servidor Zabbix.

[comment]: # ({/92d3eff0-b57e989d})

[comment]: # ({dbc419d0-c8d8910c})
##### TLSServerCertIssuer

O emissor do certificado do servidor permitido.

[comment]: # ({/dbc419d0-c8d8910c})

[comment]: # ({6c82e1dd-89726b49})
##### TLSServerCertSubject

O assunto do certificado do servidor permitido.

[comment]: # ({/6c82e1dd-89726b49})

[comment]: # ({ddb80460-18ebe014})
##### TmpDir

O diretório temporário.

Padrão: `/tmp`

[comment]: # ({/ddb80460-18ebe014})

[comment]: # ({bbb8e8f8-4880108e})
##### TrapperTimeout

Especifica o tempo limite em segundos para: <br> - recuperação de dados de configuração do Zabbix server;<br> - execução de script global ou execução de comando remoto.

Padrão: `300`<br>
Intervalo: 1-300

[comment]: # ({/bbb8e8f8-4880108e})

[comment]: # ({e596e38f-4d4f80c6})
##### UnavailableDelay

Com que frequência um host é verificado quanto à disponibilidade durante o período de [indisponibilidade](/manual/appendix/items/unreachability#unavailable-interface), em segundos.

Padrão: `60`<br>
Intervalo: 1-3600

[comment]: # ({/e596e38f-4d4f80c6})

[comment]: # ({d97f2fe5-fad94d05})
##### UnreachableDelay

Com que frequência um host é verificado quanto à disponibilidade durante o período de [inacessibilidade](/manual/appendix/items/unreachability#unreachable-interface) em segundos.

Padrão: `15`<br>
Intervalo: 1-3600

[comment]: # ({/d97f2fe5-fad94d05})

[comment]: # ({4d48ad40-316715df})
##### UnreachablePeriod

Após quantos segundos de [inacessibilidade](/manual/appendix/items/unreachability#unreachable-interface) tratar um host como indisponível.

Padrão: `45`<br>
Intervalo: 1-3600

[comment]: # ({/4d48ad40-316715df})

[comment]: # ({ee4ad0a4-12e5d15b})
##### Usuário

Reduz os privilégios de um usuário específico existente no sistema.<br>Só terá efeito se for executado como "root" e se AllowRoot estiver desativado.

Padrão: `zabbix`

[comment]: # ({/ee4ad0a4-12e5d15b})

[comment]: # ({8c34598c-df11844d})
##### Vault

O provedor do cofre:<br>*HashiCorp* - HashiCorp KV Secrets Engine versão 2<br>*CyberArk* - CyberArk Central Credential Provider<br>Deve corresponder ao provedor do cofre definido no frontend.

Padrão: `HashiCorp`

[comment]: # ({/8c34598c-df11844d})

[comment]: # ({c60792b3-b096e1d2})
##### VaultDBPath
Caminho ou consulta do Vault, dependendo do Vault, de onde as credenciais para o banco de dados serão recuperadas pelas chaves.

As chaves usadas para [HashiCorp](/manual/config/secrets/hashicorp#retrieving-database-credentials) são 'password' e 'username'.

Exemplo de caminho com VaultPrefix=/v1/secret/data/zabbix/:

```default
database
```

Exemplo de caminho sem VaultPrefix:

```default
secret/zabbix/database
```

As chaves usadas para [CyberArk](/manual/config/secrets/cyberark#database-credentials) são 'Content' e 'UserName'.

Exemplo: 

```default
AppID=zabbix_server&Query=Safe=passwordSafe;Object=zabbix_proxy_database
```

Esta opção só pode ser usada se DBUser e DBPassword não estiverem especificados.

[comment]: # ({/c60792b3-b096e1d2})

[comment]: # ({c5f9e38e-8d45efef})
##### VaultPrefix
Um prefixo personalizado para o caminho ou consulta do Vault, dependendo do Vault.
Os padrões mais adequados serão usados se não especificado.<br>Observe que 'data' é automaticamente anexado após o ponto de montagem para HashiCorp se VaultPrefix não for especificado.

Exemplo de prefixo para Hashicorp:

```default
v1/secret/data/zabbix/
```

Exemplo de prefixo para Cyberark:

```default
/AIMWebService/api/Accounts?
```

[comment]: # ({/c5f9e38e-8d45efef})

[comment]: # ({d0983994-2a2c177c})
##### VaultTLSCertFile

O nome do arquivo de certificado SSL usado para autenticação do cliente.
O arquivo de certificado deve estar no formato PEM1.<br>Se o arquivo de certificado também contiver a chave privada, deixe o campo do arquivo de chave SSL vazio.<br>O diretório que contém este arquivo é especificado pelo parâmetro de configuração SSLCertLocation.<br>Esta opção pode ser omitida, mas é recomendada para o cofre CyberArkCCP.

[comment]: # ({/d0983994-2a2c177c})

[comment]: # ({7d75b3b2-7d66e718})
##### VaultTLSKeyFile

O nome do arquivo de chave privada SSL usado para autenticação do cliente.
O arquivo de chave privada deve estar no formato PEM1.<br>O diretório que contém este arquivo é especificado pelo parâmetro de configuração SSLKeyLocation.<br>Esta opção pode ser omitida, mas é recomendada para o cofre CyberArkCCP.

[comment]: # ({/7d75b3b2-7d66e718})

[comment]: # ({1d9b0801-54de6e11})
##### VaultToken

O token de autenticação do cofre da HashiCorp que deveria ter sido gerado exclusivamente para o proxy do Zabbix com permissão somente leitura para o caminho especificado no parâmetro de configuração opcional VaultDBPath.<br>É um erro se o VaultToken e a variável de ambiente VAULT\_TOKEN forem definidos ao mesmo tempo.

Obrigatório: Sim, se o Vault estiver definido como *HashiCorp*; caso contrário, não

[comment]: # ({/1d9b0801-54de6e11})

[comment]: # ({b24241d5-0ad4c413})
##### VaultURL

A URL HTTP\[S\] do servidor Vault.
O diretório de certificados CA do sistema será usado se SSLCALocation não for especificado.

Padrão: `https://127.0.0.1:8200`

[comment]: # ({/b24241d5-0ad4c413})

[comment]: # ({141b81e3-25ec9d34})
##### VMwareCacheSize

O tamanho da memória compartilhada para armazenar dados do VMware.<br>Uma verificação interna do VMware zabbix\[vmware,buffer,...\] pode ser usada para monitorar o uso do cache do VMware (consulte [Internal checks](/manual/config/items/itemtypes/internal)).<br>Observe que a memória compartilhada não é alocada se não houver instâncias do coletor do VMware configuradas para iniciar.

Padrão: `8M`<br>
Intervalo: 256K-2G

[comment]: # ({/141b81e3-25ec9d34})

[comment]: # ({fefd3f8c-cd0433e9})
##### VMwareFrequency

O atraso, em segundos, entre a coleta de dados de um único serviço da VMware.<br>Esse atraso deve ser definido como o menor intervalo de atualização de qualquer item de monitoramento da VMware.

Padrão: `60`<br>
Intervalo: 10-86400

[comment]: # ({/fefd3f8c-cd0433e9})

[comment]: # ({ce653b3f-4eb71305})
##### VMwarePerfFrequency

O atraso em segundos entre a recuperação das estatísticas do contador de desempenho de um único serviço VMware.<br>Esse atraso deve ser definido para o menor intervalo de atualização de qualquer [item](/manual/vm_monitoring/vmware_keys#footnotes) de monitoramento VMware que use contadores de desempenho VMware.

Padrão: `60`<br>
Intervalo: 10-86400

[comment]: # ({/ce653b3f-4eb71305})

[comment]: # ({80852117-c2a39b44})
##### VMwareTimeout

O número máximo de segundos que um coletor vmware aguardará por uma resposta do serviço VMware (hipervisor vCenter ou ESX).

Padrão: `10`<br>
Intervalo: 1-300

[comment]: # ({/80852117-c2a39b44})

[comment]: # ({3695d80b-336a13b8})
##### WebDriverURL
URL HTTP\[S\] da interface WebDriver.

Exemplo (usado com o Selenium WebDriver standalone server):

```default
WebDriverURL=http://localhost:4444
```

[comment]: # ({/3695d80b-336a13b8})

[comment]: # ({03c1c198-9f551d31})
#### Notas de rodapé

^**1**^ DBSocket e DBPort são mutuamente exclusivos na configuração do proxy.
Especifique apenas um ou deixe ambos indefinidos.

[comment]: # ({/03c1c198-9f551d31})
